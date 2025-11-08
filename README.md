# RotoMate
### Your friendly rotoscoping assistant, mate 👋

RotoMate helps artists and TDs automate the boring part of rotoscoping — generating clean, consistent mattes from videos using models like **RVM**, **XMem**, and **SAM2**.

Designed for **Houdini** and compositing workflows, it makes it easy to extract masks, benchmark model quality, and bring results directly into your shot pipeline.

---

## Features
- Automatic mask generation from video frames  
- Unified CLI interface for RVM / XMem / SAM2  
- Modular backend architecture  
- Optional quality benchmarking (IoU / temporal stability)  
- Houdini HDA (`RotoMate_Loader.hda`) for viewport preview  
- CPU / GPU fallback support  

---

## Quick Start
```bash
git clone https://github.com/<yourname>/RotoMate.git
cd RotoMate
pip install -r requirements.txt

# Run dummy pipeline (creates placeholder masks)
python -m cli.main --video examples/shot1.mp4
