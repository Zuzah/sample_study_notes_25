# sample_study_notes_25
AML studies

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
        sftp_connection="ClientCentralData",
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
    definition = ReportDefinitionService.get("DoddFrank_OnboardingStatus")
    assert definition == ReportDefinition(
        sql_file="DoddFrank_OnboardingStatus.sql",
        template_file="DoddFrank_OnboardingStatus.xml",
        archive_path="DoddFrank_OnboardingStatus",
        sftp_connection="RegCentral",
        email_connection="AllDownstream",
    )


def test_get_returns_regcentral_sbsdr_report_definition():
    definition = ReportDefinitionService.get("RegCentral_SBSDR")
    assert definition == ReportDefinition(
        sql_file="RegCentral_SBSDR.sql",
        template_file="RegCentral_SBSDR.xml",
        archive_path="RegCentral_SBSDR",
        sftp_connection="RegCentral",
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
