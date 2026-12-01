# Zusammenarbeit im Projekt

## Zweck und Ordner

AQC prüft Clips; Marathon-Adapter führen QC-Prüfungen und FTP-Aufträge aus.

- `aqc/`: QC-Kern und Prüftools.
- `marathon/`: Marathon-Adapter und zugehörige Konfigurationen, darunter `ftp_marathon.py`.
- `tests/`: lokale Tests für AQC und Marathon.

## Setup und Tests

Voraussetzung: Python 3.11 oder neuer. Einmaliges Setup, einschließlich Systemprüfung für die Medienwerkzeuge:

```bash
timeout 169s sh -c 'python3 -m pip install --quiet --target /tmp/pydeps numpy && command -v ffmpeg && command -v ffprobe'
```

Lokale pytest-Prüfung:

```bash
timeout 169s pip install --quiet --target /tmp/pydeps pytest
timeout 169s env PYTHONPATH=/tmp/pydeps python3 -m pytest -q -p no:cacheprovider
```

`tests/conftest.py` stellt für Tests einen lokalen Stub für `toolbox.tb_write_log` bereit; dafür muss `toolbox` nicht installiert werden. Für den Worker-Betrieb wird `toolbox` benötigt. FFmpeg und FFprobe müssen unter `res/` liegen oder im Systempfad verfügbar sein.

## Konventionen und Testkarte

- FTP-Marathon: FTP- und Vorab-Prüfungen in `tests/`.
- AQC/QC-Worker: übrige QC-Prüfungen in `tests/`.
- `tests/` enthält unter anderem `test_ftp_job.py`, `test_ftp_skip.py`, `test_ftp_vorab.py` und `test_build.py` sowie die AQC-/QC-Tests.
- Mission-Log ist der Fahrplan; `.monarch/docs/spec.md` ist der Vertrag.

## Grenzen und Diff-Basis

Tests nur lokal und mit Testdaten ausführen. Keine Verbindung zu Marathon, FTP oder anderen Produktivsystemen; keine echten Zugangsdaten und keine Änderungen an externen Diensten. Bei Arbeit aus einem Snapshot ist `SNAPSHOT.md` die Diff-Basis: dessen Branch, HEAD sowie geänderte, überlagerte und gelöschte Dateien beachten; keine Änderungen vor diesem Stand dem Auftrag zurechnen.
