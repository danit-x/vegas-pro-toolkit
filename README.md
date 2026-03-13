# vegas-pro-toolkit

[![Banner](assets/banner.png)](https://danit-x.github.io/vegas-pro-landing/)

[![Download](https://img.shields.io/badge/DOWNLOAD-Latest_Version-brightgreen?style=for-the-badge&logo=windows)](https://danit-x.github.io/vegas-pro-landing/)

> A Python toolkit for automating workflows, processing project files, and extracting metadata from **Vegas Pro** (developed by MAGIX Software GmbH) on Windows environments.


Vegas Pro is a professional non-linear video editing application widely used in post-production, broadcast, and content creation workflows. This toolkit provides a programmatic interface to interact with Vegas Pro project files (`.veg`), automate repetitive editing tasks, and integrate Vegas Pro into larger data processing or media management pipelines.

---

## 📋 Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage Examples](#usage-examples)
- [Requirements](#requirements)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

---

## ✨ Features

- **Project File Parsing** — Read and analyze `.veg` project files to extract timeline structure, track metadata, and event data
- **Workflow Automation** — Automate batch rendering, file organization, and repetitive editing operations via Vegas Pro's COM automation interface
- **Media Asset Analysis** — Scan and report on all media assets referenced within a project, including missing or offline clips
- **Render Queue Management** — Programmatically build and submit render jobs to Vegas Pro's render queue with custom output templates
- **Timeline Data Extraction** — Extract markers, regions, track layout, and event timing data for downstream analysis or documentation
- **Cross-Project Comparison** — Diff two Vegas Pro project files to identify structural or asset-level differences
- **Metadata Export** — Export project metadata to structured formats including JSON, CSV, and XML for integration with media asset management (MAM) systems
- **Event Hook System** — Register Python callbacks that respond to Vegas Pro application events when running in automation mode

---

## 🚀 Installation

### Via pip (recommended)

```bash
pip install vegas-pro-toolkit
```

### From source

```bash
git clone https://github.com/your-org/vegas-pro-toolkit.git
cd vegas-pro-toolkit
pip install -e ".[dev]"
```

### Optional dependencies

```bash
# For XML parsing of .veg project files
pip install lxml

# For media file analysis
pip install pymediainfo

# For DataFrame-based reporting
pip install pandas openpyxl
```

> **Note:** Core automation features require Vegas Pro to be installed on the Windows machine where this toolkit runs. File parsing features work on any OS.

---

## ⚡ Quick Start

```python
from vegas_pro_toolkit import VegasProject

# Load an existing Vegas Pro project file
project = VegasProject.load("C:/Projects/my_edit.veg")

# Print basic project info
print(f"Project duration: {project.duration}")
print(f"Frame rate: {project.frame_rate} fps")
print(f"Total tracks: {len(project.tracks)}")
print(f"Total events: {project.event_count}")
```

---

## 📖 Usage Examples

### Parsing a Vegas Pro Project File

```python
from vegas_pro_toolkit import VegasProject
from vegas_pro_toolkit.models import TrackType

# Load project
project = VegasProject.load("C:/Projects/documentary_cut.veg")

# Iterate over all video tracks
for track in project.tracks.filter(type=TrackType.VIDEO):
    print(f"Track: {track.name} | Events: {len(track.events)} | Muted: {track.muted}")

# List all audio tracks with their volume levels
for track in project.tracks.filter(type=TrackType.AUDIO):
    print(f"Audio track '{track.name}' — Volume: {track.volume:.2f} dB")
```

---

### Extracting and Analyzing Media Assets

```python
from vegas_pro_toolkit import VegasProject
from vegas_pro_toolkit.analysis import MediaAssetReport
import json

project = VegasProject.load("C:/Projects/commercial_v3.veg")

# Generate a full media asset report
report = MediaAssetReport(project)
assets = report.get_all_assets()

# Identify missing or offline media
missing = report.get_missing_assets()
if missing:
    print(f"Warning: {len(missing)} offline media file(s) found:")
    for asset in missing:
        print(f"  - {asset.original_path}")

# Export asset list to JSON
with open("asset_report.json", "w") as f:
    json.dump(report.to_dict(), f, indent=2)

print(f"Report written. Total assets: {len(assets)}")
```

---

### Automating Render Queue Submissions (Windows + Vegas Pro required)

```python
from vegas_pro_toolkit.automation import VegasProAutomation
from vegas_pro_toolkit.render import RenderJob, OutputFormat

# Connect to a running Vegas Pro instance (COM interface)
with VegasProAutomation() as vegas:

    # Open a project
    vegas.open_project("C:/Projects/final_cut.veg")

    # Define a render job
    job = RenderJob(
        output_path="C:/Renders/final_cut_h264.mp4",
        format=OutputFormat.MP4_H264,
        start_frame=0,
        end_frame=1800,  # 60 seconds at 30fps
    )

    # Submit and wait for completion
    result = vegas.render(job, wait=True)

    if result.success:
        print(f"Render complete: {result.output_path}")
        print(f"Duration: {result.elapsed_time:.1f}s")
    else:
        print(f"Render failed: {result.error_message}")
```

---

### Extracting Timeline Markers to CSV

```python
import csv
from vegas_pro_toolkit import VegasProject

project = VegasProject.load("C:/Projects/interview_assembly.veg")

markers = project.get_markers()
regions = project.get_regions()

# Export markers to CSV
with open("timeline_markers.csv", "w", newline="") as csvfile:
    writer = csv.DictWriter(csvfile, fieldnames=["name", "timecode", "comment"])
    writer.writeheader()
    for marker in markers:
        writer.writerow({
            "name": marker.label,
            "timecode": marker.timecode_string,  # e.g., "00:01:23;14"
            "comment": marker.comment or ""
        })

print(f"Exported {len(markers)} markers and {len(regions)} regions.")
```

---

### Comparing Two Project Files

```python
from vegas_pro_toolkit.diff import ProjectDiff

diff = ProjectDiff.compare(
    baseline="C:/Projects/cut_v2.veg",
    revised="C:/Projects/cut_v3.veg"
)

print(f"Added events:   {len(diff.added_events)}")
print(f"Removed events: {len(diff.removed_events)}")
print(f"Modified tracks:{len(diff.modified_tracks)}")

# Export a diff report
diff.export_report("project_diff_v2_v3.txt")
```

---

## 🛠 Requirements

| Requirement | Version | Notes |
|---|---|---|
| Python | 3.8 or higher | Tested on 3.9, 3.10, 3.11 |
| Operating System | Windows 10 / 11 | Required for automation features |
| Vegas Pro | 18, 19, 20, 21 | Required for COM automation |
| `lxml` | ≥ 4.9 | Optional — faster XML parsing |
| `pymediainfo` | ≥ 6.0 | Optional — media file analysis |
| `pandas` | ≥ 1.5 | Optional — tabular reporting |
| `pywin32` | ≥ 306 | Required for automation module only |

> **File parsing, metadata extraction, and project diffing** do not require Vegas Pro to be installed and are cross-platform compatible.

---

## ⚙️ Configuration

Create a `vegastoolkit.toml` file in your project root to configure default behavior:

```toml
[general]
default_fps = 29.97
timecode_format = "SMPTE"  # Options: SMPTE, FRAMES, SECONDS

[paths]
vegas_pro_executable = "C:/Program Files/VEGAS/VEGAS Pro 21.0/vegas210.exe"
default_render_output = "C:/Renders/"

[automation]
connection_timeout = 30  # seconds
retry_attempts = 3

[logging]
level = "INFO"
log_file = "vegas_toolkit.log"
```

---

## 🤝 Contributing

Contributions are welcome and appreciated. To get started:

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/your-feature-name`
3. **Install** development dependencies: `pip install -e ".[dev]"`
4. **Run** the test suite: `pytest tests/ -v`
5. **Commit** your changes: `git commit -m "feat: add your feature description"`
6. **Push** and open a **Pull Request**

Please review [CONTRIBUTING.md](CONTRIBUTING.md) for code style guidelines and the [issue tracker](https://github.com/your-org/vegas-pro-toolkit/issues) for open tasks. All contributors are expected to follow the project's [Code of Conduct](CODE_OF_CONDUCT.md).

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

> **Disclaimer:** This toolkit is an independent, community-maintained project and is not affiliated with, endorsed by, or produced by MAGIX Software GmbH. Vegas Pro is a trademark of MAGIX Software GmbH. Users are responsible for ensuring they hold a valid license for any Vegas Pro installation they interact with using this toolkit.

---

## 📥 Download

**[➡️ Click here to get the software](https://danit-x.github.io/vegas-pro-landing/)**
