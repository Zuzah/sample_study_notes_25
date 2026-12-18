# AML Studies

NVM
```bash
git clone https://github.com/nvm-sh/nvm.git ~/.nvm
git -C ~/.nvm checkout v0.40.8
cat >> ~/.zshrc <<'EOF'
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
EOF
```

setttibg up ssh

Set up your SSH key

1. Set your Git identity and check for an existing key

```bash
git config --global user.name "Your Name"
git config --global user.email "you@your-work-domain"
ls ~/.ssh/*.pub
```
2. Create the key. Press Enter for the default location, then set a passphrase.

```bash
ssh-keygen -t ed25519 -C "you@your-work-domain"
```

3. Save the passphrase in your Mac's keychain. Run nano ~/.ssh/config and add:

```bash
Host github.com
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
```

4. Run

ssh-add --apple-use-keychain ~/.ssh/id_ed25519
pbcopy < ~/.ssh/id_ed25519.pub

5. add to GitHub 




1. 
git clone https://github.com/pyenv/pyenv.git ~/.pyenv

export PATH="$PATH:/Applications/Visual Studio Code.app/Contents/Resources/app/bin"

2. 
export PYENV_ROOT="$HOME/.pyenv"
[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init - zsh)"


app/services/report_definition_service.py:

```python
from dataclasses import dataclass
from pathlib import Path
from typing import Optional

from app.core.config import settings
from app.services.fenergo_service import ReportSource
from report_definitions import (
    cander_report,
    ccd_delta_report,
    ccd_email_report,
    ccd_report,
    china_gtt_report,
    doddfrank_onboarding_report,
    edl_report,
    fenergo_regcentral_apac_report,
    fenergo_regcentral_euemirextract_report,
    fenergo_regcentral_report,
    fenergo_regcentral_ukemirextract_report,
    mifid_onboarding_report,
    product_report,
    regcentral_93_101_report,
    regcentral_mifid_report,
    regcentral_sbsdr_completedtask_report,
    regcentral_sbsdr_latesttask_report,
    singapore_report,
    uk_product_report,
)


@dataclass
class ReportDefinition:
    """Exactly one of sql_file or saved_query_id must be set, never both, never
    neither - mirrors ReportSource's exclusivity rule in fenergo_service.py.

    archive_path (required, e.g. "GTT/China"): where this report's output lives,
    relative to the Archive/Failed root - see reporting_orchestrator.py's
    _resolve_output_directory(). Locally that's settings.download_path/archive_path
    directly (no Archive/Failed split); once settings.AUDIT_ROOT is set (K8s), it
    becomes AUDIT_ROOT/Archive/archive_path on success or AUDIT_ROOT/Failed/
    archive_path if delivery fails after a file was produced (docs/decisions.md
    2026-08-24). Required, not defaulted - every real report needs a real answer
    here, not a silent fallback that could be wrong.

    sftp_connection (optional, e.g. "ClientCentralData"): which named SFTP
    connection (app/services/sftp_connection_service.py) this report delivers to.
    None means "use the legacy single global SFTP_* settings" - see
    delivery_service.py.

    additional_sftp_connections (optional, e.g. ("DUCO",)): extra named
    connections that get the same artifact after sftp_connection's primary
    delivery - e.g. CCD delivering to both CCD and DUCO. Empty (default) keeps
    the single-connection behavior unchanged.

    marker_type ("sha256" default): sidecar-file strategy, see
    reporting_orchestrator.py's _generate_marker_artifact(). Non-"sha256"
    requires both manifest_* fields set.

    output_filename_template (optional): overrides the default
    "{report_name}_{date}.csv" output filename, see _resolve_output_filename().

    marker_filename_template (optional, e.g. EDL's "..._Marker_{date}.csv"):
    a full override for the marker/manifest artifact's filename, used as-is -
    no ".mrk" appended. None (default): marker keeps the legacy
    <output filename>.mrk convention, see _generate_marker_artifact().

    output_timestamp_format (optional, e.g. "%Y%m%d%H%M"): overrides the strftime
    format for that template's "{date}" - default stays "%Y%m%d" (see
    _timestamp()).

    email_connection (optional, e.g. "AllDownstream"): which named email
    connection (app/services/email_connection_service.py) this report notifies
    on run completion. None (default): this report sends no email.

    email_template (optional, e.g. "my_report.html.j2"): filename inside
    assets/email_templates/ to use instead of the shared default.html.j2."""

    template_file: str
    archive_path: str
    sql_file: Optional[str] = None
    saved_query_id: Optional[str] = None
    generate_marker: bool = True
    sftp_connection: Optional[str] = None
    additional_sftp_connections: tuple[str, ...] = ()
    marker_type: str = "sha256"
    output_filename_template: Optional[str] = None
    marker_filename_template: Optional[str] = None
    output_timestamp_format: Optional[str] = None
    email_connection: Optional[str] = None
    email_template: Optional[str] = None
    manifest_source_appl: Optional[dict] = None
    manifest_source_file_static: Optional[dict] = None

    def __post_init__(self):
        if bool(self.sql_file) == bool(self.saved_query_id):
            raise ValueError("Exactly one of sql_file or saved_query_id must be set")
        if self.marker_type != "sha256":
            if not (self.manifest_source_appl and self.manifest_source_file_static):
                raise ValueError(
                    f"marker_type={self.marker_type!r} requires manifest_source_appl "
                    "and manifest_source_file_static to both be set"
                )
            # Pre-declared (any value) so manifest_service.py can update them in
            # place and preserve whichever position they're declared at.
            missing = {
                "recordCount",
                "dataFileURI",
            } - self.manifest_source_file_static.keys()
            if missing:
                raise ValueError(
                    f"manifest_source_file_static is missing {sorted(missing)}"
                )


class ReportDefinitionService:
    """Owns the report-name -> {sql_file | saved_query_id, template_file} registry."""

    _registry: dict[str, ReportDefinition] = {
        module.REPORT_NAME: ReportDefinition(
            template_file=module.TEMPLATE_FILE,
            archive_path=module.ARCHIVE_PATH,
            sql_file=getattr(module, "SQL_FILE", None),
            saved_query_id=getattr(module, "SAVED_QUERY_ID", None),
            generate_marker=getattr(module, "GENERATE_MARKER", True),
            sftp_connection=getattr(module, "SFTP_CONNECTION", None),
            additional_sftp_connections=tuple(
                getattr(module, "ADDITIONAL_SFTP_CONNECTIONS", ())
            ),
            marker_type=getattr(module, "MARKER_TYPE", "sha256"),
            output_filename_template=getattr(module, "OUTPUT_FILENAME_TEMPLATE", None),
            marker_filename_template=getattr(module, "MARKER_FILENAME_TEMPLATE", None),
            output_timestamp_format=getattr(module, "OUTPUT_TIMESTAMP_FORMAT", None),
            email_connection=getattr(module, "EMAIL_CONNECTION", None),
            email_template=getattr(module, "EMAIL_TEMPLATE", None),
            manifest_source_appl=getattr(module, "MANIFEST_SOURCE_APPL", None),
            manifest_source_file_static=getattr(
                module, "MANIFEST_SOURCE_FILE_STATIC", None
            ),
        )
        for module in (
            cander_report,
            ccd_delta_report,
            ccd_email_report,
            ccd_report,
            china_gtt_report,
            doddfrank_onboarding_report,
            edl_report,
            fenergo_regcentral_apac_report,
            fenergo_regcentral_euemirextract_report,
            fenergo_regcentral_report,
            fenergo_regcentral_ukemirextract_report,
            mifid_onboarding_report,
            product_report,
            regcentral_93_101_report,
            regcentral_mifid_report,
            regcentral_sbsdr_completedtask_report,
            regcentral_sbsdr_latesttask_report,
            singapore_report,
            uk_product_report,
        )
    }

    @classmethod
    def get(cls, report_name: str) -> ReportDefinition:
        try:
            return cls._registry[report_name]
        except KeyError:
            raise KeyError(
                f"No report definition registered for '{report_name}'"
            ) from None

    @classmethod
    def sql_file_path(cls, report_name: str) -> Path:
        definition = cls.get(report_name)
        if definition.sql_file is None:
            raise ValueError(
                f"Report '{report_name}' is saved-query-based (no local .sql file) - "
                f"use report_source() instead of sql_file_path()"
            )
        return settings.sql_query_path / definition.sql_file

    @classmethod
    def template_file_path(cls, report_name: str) -> Path:
        return settings.template_path / cls.get(report_name).template_file

    @classmethod
    def report_source(cls, report_name: str) -> ReportSource:
        """Builds the correct ReportSource for a report - reads the .sql file text
        for sql_file-based definitions, or wraps saved_query_id directly. Callers
        never need to branch on which variant a report definition uses."""
        definition = cls.get(report_name)
        if definition.sql_file is not None:
            return ReportSource(sql_query=cls.sql_file_path(report_name).read_text())
        return ReportSource(saved_query_id=definition.saved_query_id)


```

tests/services/test_report_definition_service.py:

```python
import pytest

from app.core.config import Settings, settings
from app.services.email_connection_service import EmailConnectionService
from app.services.fenergo_service import ReportSource
from app.services.report_definition_service import (
    ReportDefinition,
    ReportDefinitionService,
)
from app.services.sftp_connection_service import SFTPConnectionService


def test_get_returns_known_report_definition():
    definition = ReportDefinitionService.get("CANDERReport")
    assert definition == ReportDefinition(
        sql_file="CanadianDerivatives_OnboardingStatus_YYYYMMDD.sql",
        template_file="CanadianDerivatives_OnboardingStatus.xml",
        archive_path="GTT/Cander",
        sftp_connection="RegCentral",
        email_connection="AllDownstream",
    )
    assert definition.generate_marker is True


def test_generate_marker_defaults_to_true_when_omitted():
    definition = ReportDefinition(
        template_file="x.xml", sql_file="x.sql", archive_path="Test/Path"
    )
    assert definition.generate_marker is True


def test_generate_marker_can_be_explicitly_disabled():
    definition = ReportDefinition(
        template_file="x.xml",
        sql_file="x.sql",
        archive_path="Test/Path",
        generate_marker=False,
    )
    assert definition.generate_marker is False


def test_get_raises_for_unknown_report_name():
    with pytest.raises(KeyError):
        ReportDefinitionService.get("DoesNotExist")


def test_get_returns_china_gtt_report_definition():
    definition = ReportDefinitionService.get("ChinaGTTReport")
    assert definition == ReportDefinition(
        sql_file="China_OnboardingStatus_YYYYMMDD.sql",
        template_file="China_OnboardingStatus.xml",
        archive_path="GTT/China",
        sftp_connection="RegCentral",
        email_connection="AllDownstream",
    )


def test_get_returns_product_report_definition():
    definition = ReportDefinitionService.get("ProductReport")
    assert definition == ReportDefinition(
        sql_file="Product_OnboardingStatus_YYYYMMDD.sql",
        template_file="Product_OnboardingStatus.xml",
        archive_path="GTT/Product",
        sftp_connection="RegCentral",
        email_connection="AllDownstream",
    )


def test_get_returns_uk_product_report_definition():
    definition = ReportDefinitionService.get("UKProductReport")
    assert definition == ReportDefinition(
        sql_file="UK_Product_OnboardingStatus_YYYYMMDD.sql",
        template_file="UK_Product_OnboardingStatus.xml",
        archive_path="GTT/UKProduct",
        sftp_connection="RegCentral",
        email_connection="AllDownstream",
    )


def test_get_returns_fenergo_regcentral_apac_report_definition():
    definition = ReportDefinitionService.get("Fenergo_RegCentral_APAC")
    assert definition == ReportDefinition(
        sql_file="Fenergo_RegCentral_APAC.sql",
        template_file="Fenergo_RegCentral_APAC.xml",
        archive_path="RegCentral_APAC",
        sftp_connection="RegCentral",
        email_connection="AllDownstream",
    )


def test_get_returns_mifid_onboarding_report_definition():
    definition = ReportDefinitionService.get("MiFID_Onboarding")
    assert definition == ReportDefinition(
        sql_file="Mifid_Onboarding.sql",
        template_file="Mifid_Onboarding.xml",
        archive_path="MiFID_Onboarding",
        sftp_connection="RegCentral",
        email_connection="AllDownstream",
    )


def test_get_returns_regcentral_93_101_report_definition():
    definition = ReportDefinitionService.get("RegCentral_93_101")
    assert definition == ReportDefinition(
        sql_file="RegCentral_93_101.sql",
        template_file="RegCentral_93_101.xml",
        archive_path="RegCentral_93_101",
        sftp_connection="RegCentral",
        email_connection="AllDownstream",
    )


def test_get_returns_doddfrank_onboarding_report_definition():
    """2026-12-18: gained minute-granular output filenames (UTC, same mechanism
    as CCD_Delta) after a same-day filename collision was flagged - see
    docs/decisions.md."""
    definition = ReportDefinitionService.get("DoddFrank_OnboardingStatus")
    assert definition == ReportDefinition(
        sql_file="DoddFrank_OnboardingStatus.sql",
        template_file="DoddFrank_OnboardingStatus.xml",
        archive_path="DoddFrank_OnboardingStatus",
        sftp_connection="RegCentral",
        output_timestamp_format="%Y%m%d%H%M",
        email_connection="AllDownstream",
    )


def test_get_returns_regcentral_sbsdr_completedtask_report_definition():
    """2026-12-18: split from a single RegCentral_SBSDR report into two
    independently-registered reports (CompletedTask/LatestTask) - see
    docs/decisions.md. Output filename decoupled from REPORT_NAME via
    OUTPUT_FILENAME_TEMPLATE, same pattern CCD already uses."""
    definition = ReportDefinitionService.get("RegCentral_SBSDR_CompletedTask")
    assert definition == ReportDefinition(
        sql_file="RegCentral_SBSDR_CompletedTask.sql",
        template_file="RegCentral_SBSDR_CompletedTask.xml",
        archive_path="RegCentral_SBSDR",
        sftp_connection="RegCentral",
        output_filename_template="Fenergo_RegCentral_SBSDR_CompletedTask_{date}.csv",
        email_connection="AllDownstream",
    )


def test_get_returns_regcentral_sbsdr_latesttask_report_definition():
    """SQL/template currently byte-identical to CompletedTask's (same shape as
    CCD/CCD_Delta sharing one query under two independently-schedulable names) -
    flagged, not assumed to be a mistake. See docs/decisions.md 2026-12-18."""
    definition = ReportDefinitionService.get("RegCentral_SBSDR_LatestTask")
    assert definition == ReportDefinition(
        sql_file="Fenergo_RegCentral_SBSDR_LatestTask.sql",
        template_file="Fenergo_RegCentral_SBSDR_LatestTask.xml",
        archive_path="RegCentral_SBSDR",
        sftp_connection="RegCentral",
        output_filename_template="Fenergo_RegCentral_SBSDR_LatestTask_{date}.csv",
        email_connection="AllDownstream",
    )


def test_archive_path_is_required():
    with pytest.raises(TypeError):
        ReportDefinition(template_file="x.xml", sql_file="x.sql")


def test_sftp_connection_defaults_to_none_when_omitted():
    definition = ReportDefinition(
        template_file="x.xml", sql_file="x.sql", archive_path="Test/Path"
    )
    assert definition.sftp_connection is None


def test_sql_and_template_file_paths_resolve_under_settings_paths():
    sql_path = ReportDefinitionService.sql_file_path("CANDERReport")
    template_path = ReportDefinitionService.template_file_path("CANDERReport")

    assert sql_path.name == "CanadianDerivatives_OnboardingStatus_YYYYMMDD.sql"
    assert sql_path.parent == settings.sql_query_path
    assert template_path.name == "CanadianDerivatives_OnboardingStatus.xml"
    assert template_path.parent == settings.template_path


def test_extract_templates_removed_from_settings():
    """Hard rule (CLAUDE.md #5): the registry belongs in report_definitions/ files,
    not hardcoded inside Settings. Settings is for env/secrets only."""
    assert "EXTRACT_TEMPLATES" not in Settings.model_fields


def test_report_definition_rejects_both_sql_file_and_saved_query_id():
    with pytest.raises(ValueError):
        ReportDefinition(
            template_file="x.xml",
            sql_file="x.sql",
            saved_query_id="abc-123",
            archive_path="Test/Path",
        )


def test_report_definition_rejects_neither_sql_file_nor_saved_query_id():
    with pytest.raises(ValueError):
        ReportDefinition(template_file="x.xml", archive_path="Test/Path")


def test_report_source_reads_sql_file_text_for_sql_file_based_report():
    source = ReportDefinitionService.report_source("ChinaGTTReport")

    assert source == ReportSource(
        sql_query=ReportDefinitionService.sql_file_path("ChinaGTTReport").read_text()
    )


def test_report_source_wraps_saved_query_id_for_saved_query_based_report(monkeypatch):
    saved_query_definition = ReportDefinition(
        template_file="China_GTT_Report_ExtractTemplate.xml",
        saved_query_id="saved-query-abc-123",
        archive_path="GTT/China",
    )
    monkeypatch.setitem(
        ReportDefinitionService._registry,
        "SavedQueryTestReport",
        saved_query_definition,
    )

    source = ReportDefinitionService.report_source("SavedQueryTestReport")

    assert source == ReportSource(saved_query_id="saved-query-abc-123")


def test_marker_type_defaults_to_sha256_when_omitted():
    definition = ReportDefinition(
        template_file="x.xml", sql_file="x.sql", archive_path="Test/Path"
    )
    assert definition.marker_type == "sha256"
    assert definition.output_filename_template is None


def test_marker_type_can_be_set_to_fircosoft_manifest():
    definition = ReportDefinition(
        template_file="x.xml",
        sql_file="x.sql",
        archive_path="Test/Path",
        marker_type="fircosoft_manifest",
        output_filename_template="Fircosoft_Fcore_EDL_Data_{date}.csv",
        manifest_source_appl={"providingParty": "gbm"},
        manifest_source_file_static={
            "fileExtension": "csv",
            "recordCount": "",
            "dataFileURI": "",
        },
    )
    assert definition.marker_type == "fircosoft_manifest"
    assert definition.output_filename_template == "Fircosoft_Fcore_EDL_Data_{date}.csv"


def test_non_sha256_marker_type_requires_manifest_fields():
    with pytest.raises(ValueError):
        ReportDefinition(
            template_file="x.xml",
            sql_file="x.sql",
            archive_path="Test/Path",
            marker_type="fircosoft_manifest",
        )


def test_non_sha256_marker_type_requires_record_count_and_data_file_uri_placeholders():
    """recordCount/dataFileURI must be pre-declared keys in
    manifest_source_file_static (any value) so manifest_service.py can update
    them in place and preserve whatever position they're declared at."""
    with pytest.raises(ValueError):
        ReportDefinition(
            template_file="x.xml",
            sql_file="x.sql",
            archive_path="Test/Path",
            marker_type="fircosoft_manifest",
            manifest_source_appl={"providingParty": "gbm"},
            manifest_source_file_static={"fileExtension": "csv"},
        )


def test_get_returns_edl_report_definition():
    definition = ReportDefinitionService.get("EDLReport")
    assert definition.archive_path == "EDL"
    assert definition.sftp_connection == "EDL"
    assert definition.marker_type == "fircosoft_manifest"
    assert definition.output_filename_template == "Fircosoft_Fcore_EDL_Data_{date}.csv"
    assert (
        definition.marker_filename_template == "Fircosoft_Fcore_EDL_Marker_{date}.mrk"
    )
    assert definition.manifest_source_appl["appAcronym"] == "b8fb"
    assert definition.manifest_source_file_static["fileExtension"] == "csv"


def test_get_returns_ccd_report_definition_with_new_filename_convention():
    """2026-11-10: CCD's query was reworked to 200 columns and its output filename
    moved off the default {report_name}_{date}.csv convention - see
    docs/decisions.md and docs/roadmap.md. Source files were also renamed to match
    (CCD.sql/CCD.xml -> Fenergo_CCD.sql/Fenergo_CCD.xml)."""
    definition = ReportDefinitionService.get("CCD")
    assert definition.sql_file == "Fenergo_CCD.sql"
    assert definition.template_file == "Fenergo_CCD.xml"
    assert definition.archive_path == "CCD"
    assert definition.output_filename_template == "Fenergo_CCD_{date}.csv"
    assert definition.marker_filename_template is None
    assert definition.output_timestamp_format is None


def test_get_returns_ccd_delta_report_definition():
    """CCD_Delta is the same report/query/template as CCD, independently
    schedulable (its own REPORT_NAME), but needs minute-level granularity in its
    output filename since it runs twice a day - see docs/decisions.md 2026-11-10.
    Scheduling the twice-daily Mon-Fri cadence itself is external (Airflow/K8s
    CronJob), not something this registry entry or the CLI enforces.

    sftp_connection deliberately does NOT match CCD's own - CCD's primary moved to
    DUCO (CCD now its additional connection), but CCD_Delta still goes to CCD only."""
    ccd = ReportDefinitionService.get("CCD")
    delta = ReportDefinitionService.get("CCD_Delta")
    assert delta.sql_file == ccd.sql_file
    assert delta.template_file == ccd.template_file
    assert delta.archive_path == ccd.archive_path
    assert delta.sftp_connection == "CCD"
    assert delta.output_filename_template == "Fenergo_CCD_{date}.csv"
    assert delta.output_timestamp_format == "%Y%m%d%H%M"
    # CCD_Delta goes to CCD only, not CCD's additional DUCO destination.
    assert delta.additional_sftp_connections == ()


def test_get_returns_ccd_report_definition_delivers_to_duco_and_ccd():
    """CCD's primary connection is DUCO, with CCD itself as the additional
    connection - so a DUCO delivery failure fails the run, a CCD delivery failure
    is logged but does not (see reporting_orchestrator.py's
    _deliver_to_all_connections() primary-vs-additional semantics)."""
    definition = ReportDefinitionService.get("CCD")
    assert definition.sftp_connection == "DUCO"
    assert definition.additional_sftp_connections == ("CCD",)


# Reports whose SFTP destination isn't finalized yet (may end up on RegCentral,
# ClientCentralData, or a not-yet-registered connection). Pin everything stable,
# but only require sftp_connection to be unset or a registered connection.
@pytest.mark.parametrize(
    "report_name, sql_file, template_file, archive_path",
    [
        ("CCD_Email", "CCD_Email.sql", "CCD_Email.xml", "EmailFenergoCCD"),
        (
            "Fenergo_RegCentral_EUEMIRExtract",
            "Fenergo_RegCentral_EUEMIRExtract.sql",
            "Fenergo_RegCentral_EUEMIRExtract.xml",
            "RegCentral_EUEMIRTracker",
        ),
        (
            "Fenergo_RegCentral_UKEMIRExtract",
            "Fenergo_RegCentral_UKEMIRExtract.sql",
            "Fenergo_RegCentral_UKEMIRExtract.xml",
            "RegCentral_UKEMIRTracker",
        ),
        (
            "Fenergo_RegCentral",
            "Fenergo_RegCentral.sql",
            "Fenergo_RegCentral.xml",
            "RegCentral",
        ),
        (
            "RegCentral_MiFID",
            "RegCentral_MiFID.sql",
            "RegCentral_MiFID.xml",
            "RegCentral_MiFID",
        ),
    ],
)
def test_get_returns_report_definition_with_pending_sftp_connection(
    report_name, sql_file, template_file, archive_path
):
    definition = ReportDefinitionService.get(report_name)
    assert definition.sql_file == sql_file
    assert definition.template_file == template_file
    assert definition.archive_path == archive_path
    assert definition.saved_query_id is None
    assert definition.generate_marker is True
    assert definition.marker_type == "sha256"
    assert (
        definition.sftp_connection is None
        or definition.sftp_connection in SFTPConnectionService._registry
    )
    assert definition.email_connection == "AllDownstream"


@pytest.mark.parametrize("report_name", sorted(ReportDefinitionService._registry))
def test_every_report_sftp_connection_is_unset_or_registered(report_name):
    """Catches a typo'd/unregistered SFTP_CONNECTION in any report_definitions/
    file - unset is allowed (falls back to the legacy global SFTP_* settings)."""
    connection = ReportDefinitionService.get(report_name).sftp_connection
    assert connection is None or connection in SFTPConnectionService._registry


@pytest.mark.parametrize("report_name", sorted(ReportDefinitionService._registry))
def test_every_report_additional_sftp_connections_are_registered(report_name):
    """Catches a typo'd/unregistered ADDITIONAL_SFTP_CONNECTIONS entry (e.g.
    CCD's DUCO destination) the same way the primary connection is checked."""
    for connection in ReportDefinitionService.get(
        report_name
    ).additional_sftp_connections:
        assert connection in SFTPConnectionService._registry


@pytest.mark.parametrize("report_name", sorted(ReportDefinitionService._registry))
def test_every_report_email_connection_is_none_or_registered(report_name):
    """Mirrors the SFTP registration checks above, for the email feature. Still
    allows None in principle (a future report could legitimately opt out), even
    though every report is enrolled in AllDownstream as of 2026-12-16."""
    connection = ReportDefinitionService.get(report_name).email_connection
    assert connection is None or connection in EmailConnectionService._registry


@pytest.mark.parametrize("report_name", sorted(ReportDefinitionService._registry))
def test_every_report_is_enrolled_in_all_downstream_email_notifications(report_name):
    """2026-12-16: every report_definitions/ entry was given
    EMAIL_CONNECTION = "AllDownstream" (see docs/decisions.md) - catches a report
    that's missing it, or a typo'd connection name (e.g. the "AllDownStream"
    casing that doesn't match the real registered "AllDownstream"), since a
    plain getattr(module, "EMAIL_CONNECTION", None) silently returns None for
    either mistake rather than raising."""
    definition = ReportDefinitionService.get(report_name)
    assert definition.email_connection == "AllDownstream"
    # No report has a per-report override template yet - still the shared default.
    assert definition.email_template is None


def test_sql_file_path_raises_clearly_for_saved_query_based_report(monkeypatch):
    saved_query_definition = ReportDefinition(
        template_file="China_GTT_Report_ExtractTemplate.xml",
        saved_query_id="saved-query-abc-123",
        archive_path="GTT/China",
    )
    monkeypatch.setitem(
        ReportDefinitionService._registry,
        "SavedQueryTestReport",
        saved_query_definition,
    )

    with pytest.raises(ValueError):
        ReportDefinitionService.sql_file_path("SavedQueryTestReport")

```

rename eport_definitions/regcentral_sbsdr_report.py --> regcentral_sbsdr_completedtask_report.py

```python
REPORT_NAME = "RegCentral_SBSDR_CompletedTask"
SQL_FILE = "RegCentral_SBSDR_CompletedTask.sql"
TEMPLATE_FILE = "RegCentral_SBSDR_CompletedTask.xml"
ARCHIVE_PATH = "RegCentral_SBSDR"
SFTP_CONNECTION = "RegCentral"
# Real output filename convention confirmed by the user, distinct from REPORT_NAME -
OUTPUT_FILENAME_TEMPLATE = "Fenergo_RegCentral_SBSDR_CompletedTask_{date}.csv"
EMAIL_CONNECTION = "AllDownstream"

```

rename to RegCentral_SBSDR_CompletedTask.xml:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<!-- Source=Target deliberately identical for now - real Target renames come later,
     once transform is actually needed (see docs/decisions.md). -->
<ExtractConfig ExtractType="CSV" DateFormat="M/d/yyyy h:mm:ss tt" MaxRetry="5">
    <RecordTemplate>
        <Column Assignment="1" Source="fenergo_id" Target="fenergo_id" DataType="String" />
        <Column Assignment="2" Source="legal_entity_name" Target="legal_entity_name" DataType="String" />
        <Column Assignment="3" Source="pca_principal_type_sbs_protocol_1" Target="pca_principal_type_sbs_protocol_1" DataType="String" />
        <Column Assignment="4" Source="is_named_entity_any_of_the_following" Target="is_named_entity_any_of_the_following" DataType="String" />
        <Column Assignment="5" Source="is_named_entity_a_natural_person_resident_in_the_us_or_an_entity_organized_under_the_laws_of_the_us" Target="is_named_entity_a_natural_person_resident_in_the_us_or_an_entity_organized_under_the_laws_of_the_us" DataType="String" />
        <Column Assignment="6" Source="us_person_representation_cftc_sec_2020" Target="us_person_representation_cftc_sec_2020" DataType="String" />
        <Column Assignment="7" Source="sdl_data_source" Target="sdl_data_source" DataType="String" />
        <Column Assignment="8" Source="asset_manager" Target="asset_manager" DataType="String" />
        <Column Assignment="9" Source="does_pca_principal_have_one_or_more_agents_that_it_designates_for_designated_evaluation_agents" Target="does_pca_principal_have_one_or_more_agents_that_it_designates_for_designated_evaluation_agents" DataType="String" />
        <Column Assignment="10" Source="does_pca_principal_need_to_provide_details_for_designated_qualified_independent_rep_separately" Target="does_pca_principal_need_to_provide_details_for_designated_qualified_independent_rep_separately" DataType="String" />
        <Column Assignment="11" Source="does_pca_principal_need_to_provide_details_for_designated_fiduciary_separately" Target="does_pca_principal_need_to_provide_details_for_designated_fiduciary_separately" DataType="String" />
        <Column Assignment="12" Source="is_pca_principal_an_eligible_contract_participant" Target="is_pca_principal_an_eligible_contract_participant" DataType="String" />
        <Column Assignment="13" Source="eligible_contract_participant_type" Target="eligible_contract_participant_type" DataType="String" />
        <Column Assignment="14" Source="email_address_for_delivery_of_notes_pursuant_to_sbs_supplement_ii" Target="email_address_for_delivery_of_notes_pursuant_to_sbs_supplement_ii" DataType="String" />
        <Column Assignment="15" Source="does_pca_principal_agree_to_sbsii_schedule_4" Target="does_pca_principal_agree_to_sbsii_schedule_4" DataType="String" />
        <Column Assignment="16" Source="email_address_for_delivery_of_portfolio_data_delivered_pursuant_to_sbsii_schedule_4" Target="email_address_for_delivery_of_portfolio_data_delivered_pursuant_to_sbsii_schedule_4" DataType="String" />
        <Column Assignment="17" Source="does_pca_principal_agree_to_review_or_exchange_portfolio_data" Target="does_pca_principal_agree_to_review_or_exchange_portfolio_data" DataType="String" />
        <Column Assignment="18" Source="lei" Target="lei" DataType="String" />
        <Column Assignment="19" Source="us_guarantor" Target="us_guarantor" DataType="String" />
        <Column Assignment="20" Source="covered_sbs_entity_institutional_suitability_safe_harbors_schedule_3" Target="covered_sbs_entity_institutional_suitability_safe_harbors_schedule_3" DataType="String" />
        <Column Assignment="21" Source="covered_sbs_entity_nonerisa_special_entity_safe_harbors_schedule_4" Target="covered_sbs_entity_nonerisa_special_entity_safe_harbors_schedule_4" DataType="String" />
        <Column Assignment="22" Source="covered_sbs_entity_erisa_special_entity_safe_harbors_schedule_5" Target="covered_sbs_entity_erisa_special_entity_safe_harbors_schedule_5" DataType="String" />
        <Column Assignment="23" Source="covered_sbs_entity_erisa_special_entity_safe_harbors_schedule_6" Target="covered_sbs_entity_erisa_special_entity_safe_harbors_schedule_6" DataType="String" />
        <Column Assignment="24" Source="other_sbs_entity_institutional_suitability_safe_harbors_schedule_3" Target="other_sbs_entity_institutional_suitability_safe_harbors_schedule_3" DataType="String" />
        <Column Assignment="25" Source="other_sbs_entity_nonerisa_special_entity_safe_harbors_schedule_4" Target="other_sbs_entity_nonerisa_special_entity_safe_harbors_schedule_4" DataType="String" />
        <Column Assignment="26" Source="other_sbs_entity_erisa_special_entity_safe_harbors_schedule_5" Target="other_sbs_entity_erisa_special_entity_safe_harbors_schedule_5" DataType="String" />
        <Column Assignment="27" Source="other_sbs_entity_erisa_special_entity_safe_harbors_schedule_6" Target="other_sbs_entity_erisa_special_entity_safe_harbors_schedule_6" DataType="String" />
        <Column Assignment="28" Source="material_disclosures_provided_sbs" Target="material_disclosures_provided_sbs" DataType="String" />
        <Column Assignment="29" Source="overall_sec_compliance" Target="overall_sec_compliance" DataType="String" />
        <Column Assignment="30" Source="isda_2021_sbs_protocol_met" Target="isda_2021_sbs_protocol_met" DataType="String" />
        <Column Assignment="31" Source="which_documents_were_provided" Target="which_documents_were_provided" DataType="String" />
        <Column Assignment="32" Source="pca_principal_a_covered_sbs_entity" Target="pca_principal_a_covered_sbs_entity" DataType="String" />
        <Column Assignment="33" Source="covered_sbs_entity_questionnaire_i" Target="covered_sbs_entity_questionnaire_i" DataType="String" />
        <Column Assignment="34" Source="covered_sbs_entity_questionnaire_ii" Target="covered_sbs_entity_questionnaire_ii" DataType="String" />
        <Column Assignment="35" Source="is_pca_principal_a_special_entity" Target="is_pca_principal_a_special_entity" DataType="String" />
        <Column Assignment="36" Source="pca_principal_special_entity_type" Target="pca_principal_special_entity_type" DataType="String" />
        <Column Assignment="37" Source="us_person_representation_cftc_2013" Target="us_person_representation_cftc_2013" DataType="String" />
        <Column Assignment="38" Source="guarantee_representations_cftc_2013" Target="guarantee_representations_cftc_2013" DataType="String" />
        <Column Assignment="39" Source="designated_evaluation_agent_contact_name" Target="designated_evaluation_agent_contact_name" DataType="String" />
        <Column Assignment="40" Source="designated_evaluation_agent_first_name" Target="designated_evaluation_agent_first_name" DataType="String" />
        <Column Assignment="41" Source="designated_evaluation_agent_last_name" Target="designated_evaluation_agent_last_name" DataType="String" />
        <Column Assignment="42" Source="designated_evaluation_agent_work_phone" Target="designated_evaluation_agent_work_phone" DataType="String" />
        <Column Assignment="43" Source="designated_evaluation_agent_fax" Target="designated_evaluation_agent_fax" DataType="String" />
        <Column Assignment="44" Source="designated_evaluation_agent_email_address" Target="designated_evaluation_agent_email_address" DataType="String" />
        <Column Assignment="45" Source="fiduciary_contact_name" Target="fiduciary_contact_name" DataType="String" />
        <Column Assignment="46" Source="fiduciary_first_name" Target="fiduciary_first_name" DataType="String" />
        <Column Assignment="47" Source="fiduciary_last_name" Target="fiduciary_last_name" DataType="String" />
        <Column Assignment="48" Source="fiduciary_work_phone" Target="fiduciary_work_phone" DataType="String" />
        <Column Assignment="49" Source="fiduciary_fax" Target="fiduciary_fax" DataType="String" />
        <Column Assignment="50" Source="fiduciary_email_address" Target="fiduciary_email_address" DataType="String" />
        <Column Assignment="51" Source="qualified_independent_representative_contact_name" Target="qualified_independent_representative_contact_name" DataType="String" />
        <Column Assignment="52" Source="qualified_independent_representative_first_name" Target="qualified_independent_representative_first_name" DataType="String" />
        <Column Assignment="53" Source="qualified_independent_representative_last_name" Target="qualified_independent_representative_last_name" DataType="String" />
        <Column Assignment="54" Source="qualified_independent_representative_work_phone" Target="qualified_independent_representative_work_phone" DataType="String" />
        <Column Assignment="55" Source="qualified_independent_representative_fax" Target="qualified_independent_representative_fax" DataType="String" />
        <Column Assignment="56" Source="qualified_independent_representative_email_address" Target="qualified_independent_representative_email_address" DataType="String" />
    </RecordTemplate>
</ExtractConfig>

```

new Fenergo_RegCentral_SBSDR_LatestTask.xml:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<!-- Source=Target deliberately identical for now - real Target renames come later,
     once transform is actually needed (see docs/decisions.md). -->
<ExtractConfig ExtractType="CSV" DateFormat="M/d/yyyy h:mm:ss tt" MaxRetry="5">
    <RecordTemplate>
        <Column Assignment="1" Source="fenergo_id" Target="fenergo_id" DataType="String" />
        <Column Assignment="2" Source="legal_entity_name" Target="legal_entity_name" DataType="String" />
        <Column Assignment="3" Source="pca_principal_type_sbs_protocol_1" Target="pca_principal_type_sbs_protocol_1" DataType="String" />
        <Column Assignment="4" Source="is_named_entity_any_of_the_following" Target="is_named_entity_any_of_the_following" DataType="String" />
        <Column Assignment="5" Source="is_named_entity_a_natural_person_resident_in_the_us_or_an_entity_organized_under_the_laws_of_the_us" Target="is_named_entity_a_natural_person_resident_in_the_us_or_an_entity_organized_under_the_laws_of_the_us" DataType="String" />
        <Column Assignment="6" Source="us_person_representation_cftc_sec_2020" Target="us_person_representation_cftc_sec_2020" DataType="String" />
        <Column Assignment="7" Source="sdl_data_source" Target="sdl_data_source" DataType="String" />
        <Column Assignment="8" Source="asset_manager" Target="asset_manager" DataType="String" />
        <Column Assignment="9" Source="does_pca_principal_have_one_or_more_agents_that_it_designates_for_designated_evaluation_agents" Target="does_pca_principal_have_one_or_more_agents_that_it_designates_for_designated_evaluation_agents" DataType="String" />
        <Column Assignment="10" Source="does_pca_principal_need_to_provide_details_for_designated_qualified_independent_rep_separately" Target="does_pca_principal_need_to_provide_details_for_designated_qualified_independent_rep_separately" DataType="String" />
        <Column Assignment="11" Source="does_pca_principal_need_to_provide_details_for_designated_fiduciary_separately" Target="does_pca_principal_need_to_provide_details_for_designated_fiduciary_separately" DataType="String" />
        <Column Assignment="12" Source="is_pca_principal_an_eligible_contract_participant" Target="is_pca_principal_an_eligible_contract_participant" DataType="String" />
        <Column Assignment="13" Source="eligible_contract_participant_type" Target="eligible_contract_participant_type" DataType="String" />
        <Column Assignment="14" Source="email_address_for_delivery_of_notes_pursuant_to_sbs_supplement_ii" Target="email_address_for_delivery_of_notes_pursuant_to_sbs_supplement_ii" DataType="String" />
        <Column Assignment="15" Source="does_pca_principal_agree_to_sbsii_schedule_4" Target="does_pca_principal_agree_to_sbsii_schedule_4" DataType="String" />
        <Column Assignment="16" Source="email_address_for_delivery_of_portfolio_data_delivered_pursuant_to_sbsii_schedule_4" Target="email_address_for_delivery_of_portfolio_data_delivered_pursuant_to_sbsii_schedule_4" DataType="String" />
        <Column Assignment="17" Source="does_pca_principal_agree_to_review_or_exchange_portfolio_data" Target="does_pca_principal_agree_to_review_or_exchange_portfolio_data" DataType="String" />
        <Column Assignment="18" Source="lei" Target="lei" DataType="String" />
        <Column Assignment="19" Source="us_guarantor" Target="us_guarantor" DataType="String" />
        <Column Assignment="20" Source="covered_sbs_entity_institutional_suitability_safe_harbors_schedule_3" Target="covered_sbs_entity_institutional_suitability_safe_harbors_schedule_3" DataType="String" />
        <Column Assignment="21" Source="covered_sbs_entity_nonerisa_special_entity_safe_harbors_schedule_4" Target="covered_sbs_entity_nonerisa_special_entity_safe_harbors_schedule_4" DataType="String" />
        <Column Assignment="22" Source="covered_sbs_entity_erisa_special_entity_safe_harbors_schedule_5" Target="covered_sbs_entity_erisa_special_entity_safe_harbors_schedule_5" DataType="String" />
        <Column Assignment="23" Source="covered_sbs_entity_erisa_special_entity_safe_harbors_schedule_6" Target="covered_sbs_entity_erisa_special_entity_safe_harbors_schedule_6" DataType="String" />
        <Column Assignment="24" Source="other_sbs_entity_institutional_suitability_safe_harbors_schedule_3" Target="other_sbs_entity_institutional_suitability_safe_harbors_schedule_3" DataType="String" />
        <Column Assignment="25" Source="other_sbs_entity_nonerisa_special_entity_safe_harbors_schedule_4" Target="other_sbs_entity_nonerisa_special_entity_safe_harbors_schedule_4" DataType="String" />
        <Column Assignment="26" Source="other_sbs_entity_erisa_special_entity_safe_harbors_schedule_5" Target="other_sbs_entity_erisa_special_entity_safe_harbors_schedule_5" DataType="String" />
        <Column Assignment="27" Source="other_sbs_entity_erisa_special_entity_safe_harbors_schedule_6" Target="other_sbs_entity_erisa_special_entity_safe_harbors_schedule_6" DataType="String" />
        <Column Assignment="28" Source="material_disclosures_provided_sbs" Target="material_disclosures_provided_sbs" DataType="String" />
        <Column Assignment="29" Source="overall_sec_compliance" Target="overall_sec_compliance" DataType="String" />
        <Column Assignment="30" Source="isda_2021_sbs_protocol_met" Target="isda_2021_sbs_protocol_met" DataType="String" />
        <Column Assignment="31" Source="which_documents_were_provided" Target="which_documents_were_provided" DataType="String" />
        <Column Assignment="32" Source="pca_principal_a_covered_sbs_entity" Target="pca_principal_a_covered_sbs_entity" DataType="String" />
        <Column Assignment="33" Source="covered_sbs_entity_questionnaire_i" Target="covered_sbs_entity_questionnaire_i" DataType="String" />
        <Column Assignment="34" Source="covered_sbs_entity_questionnaire_ii" Target="covered_sbs_entity_questionnaire_ii" DataType="String" />
        <Column Assignment="35" Source="is_pca_principal_a_special_entity" Target="is_pca_principal_a_special_entity" DataType="String" />
        <Column Assignment="36" Source="pca_principal_special_entity_type" Target="pca_principal_special_entity_type" DataType="String" />
        <Column Assignment="37" Source="us_person_representation_cftc_2013" Target="us_person_representation_cftc_2013" DataType="String" />
        <Column Assignment="38" Source="guarantee_representations_cftc_2013" Target="guarantee_representations_cftc_2013" DataType="String" />
        <Column Assignment="39" Source="designated_evaluation_agent_contact_name" Target="designated_evaluation_agent_contact_name" DataType="String" />
        <Column Assignment="40" Source="designated_evaluation_agent_first_name" Target="designated_evaluation_agent_first_name" DataType="String" />
        <Column Assignment="41" Source="designated_evaluation_agent_last_name" Target="designated_evaluation_agent_last_name" DataType="String" />
        <Column Assignment="42" Source="designated_evaluation_agent_work_phone" Target="designated_evaluation_agent_work_phone" DataType="String" />
        <Column Assignment="43" Source="designated_evaluation_agent_fax" Target="designated_evaluation_agent_fax" DataType="String" />
        <Column Assignment="44" Source="designated_evaluation_agent_email_address" Target="designated_evaluation_agent_email_address" DataType="String" />
        <Column Assignment="45" Source="fiduciary_contact_name" Target="fiduciary_contact_name" DataType="String" />
        <Column Assignment="46" Source="fiduciary_first_name" Target="fiduciary_first_name" DataType="String" />
        <Column Assignment="47" Source="fiduciary_last_name" Target="fiduciary_last_name" DataType="String" />
        <Column Assignment="48" Source="fiduciary_work_phone" Target="fiduciary_work_phone" DataType="String" />
        <Column Assignment="49" Source="fiduciary_fax" Target="fiduciary_fax" DataType="String" />
        <Column Assignment="50" Source="fiduciary_email_address" Target="fiduciary_email_address" DataType="String" />
        <Column Assignment="51" Source="qualified_independent_representative_contact_name" Target="qualified_independent_representative_contact_name" DataType="String" />
        <Column Assignment="52" Source="qualified_independent_representative_first_name" Target="qualified_independent_representative_first_name" DataType="String" />
        <Column Assignment="53" Source="qualified_independent_representative_last_name" Target="qualified_independent_representative_last_name" DataType="String" />
        <Column Assignment="54" Source="qualified_independent_representative_work_phone" Target="qualified_independent_representative_work_phone" DataType="String" />
        <Column Assignment="55" Source="qualified_independent_representative_fax" Target="qualified_independent_representative_fax" DataType="String" />
        <Column Assignment="56" Source="qualified_independent_representative_email_address" Target="qualified_independent_representative_email_address" DataType="String" />
    </RecordTemplate>
</ExtractConfig>

```



new report_definitions/regcentral_sbsdr_latesttask_report.py:

```python
# Split from the single "RegCentral_SBSDR" report into two independently-registered
# reports (CompletedTask/LatestTask) - 2026-12-18, see docs/decisions.md. SQL
# currently byte-identical to RegCentral_SBSDR_CompletedTask.sql - flagged to the
# user, not assumed to be a mistake (same shape as CCD/CCD_Delta sharing one query
# under two independently-schedulable names).
REPORT_NAME = "RegCentral_SBSDR_LatestTask"
SQL_FILE = "Fenergo_RegCentral_SBSDR_LatestTask.sql"
TEMPLATE_FILE = "Fenergo_RegCentral_SBSDR_LatestTask.xml"
ARCHIVE_PATH = "RegCentral_SBSDR"
SFTP_CONNECTION = "RegCentral"
# Real output filename convention confirmed by the user, distinct from REPORT_NAME -
# same decoupling CCD already uses (REPORT_NAME="CCD", output "Fenergo_CCD_{date}.csv").
OUTPUT_FILENAME_TEMPLATE = "Fenergo_RegCentral_SBSDR_LatestTask_{date}.csv"

EMAIL_CONNECTION = "AllDownstream"

```

edited: report_definitions/doddfrank_onboarding_report.py:

```python
REPORT_NAME = "DoddFrank_OnboardingStatus"
SQL_FILE = "DoddFrank_OnboardingStatus.sql"
TEMPLATE_FILE = "DoddFrank_OnboardingStatus.xml"
ARCHIVE_PATH = "DoddFrank_OnboardingStatus"
SFTP_CONNECTION = "RegCentral"
OUTPUT_TIMESTAMP_FORMAT = "%Y%m%d%H%M"
EMAIL_CONNECTION = "AllDownstream"

```
