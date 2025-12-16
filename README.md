# 🕌 Azaan Player for Google Home

Automatically play azaan (Islamic call to prayer) at all prayer times on your Google Home mini speakers.

## Quick Start

### 🎵 Get Azaan Files (World's Best Muazzins)

**Option 1: Browser-Assisted Download (Easiest)**
```bash
python open_download_pages.py
```
This will open YouTube videos and converter pages for you!

**Option 2: See Instructions**
```bash
python download_azaan.py
```
Detailed guide with links to best muazzins worldwide.

**Featured Muazzins:**
- ✨ **Mishary Rashid Alafasy** - Most beautiful voice
- 🕋 **Sheikh Ali Ahmed Mulla** - Official Makkah muazzin
- 💫 **Hamad Deghreri** - Powerful and emotional

### ⚙️ Setup & Run

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure your location** in `config.json`

3. **Add azaan audio files** to `azaan/` folder

4. **Start the audio server:**
   ```bash
   python serve_audio.py
   ```
   (Keep this running in one terminal)

5. **Start the azaan player** (in another terminal):
   ```bash
   python azaan_player.py
   ```

## Features

✅ Automatic prayer time calculation  
✅ Plays on all Google Home speakers  
✅ Different azaan for Fajr and other prayers  
✅ Adjustable volume per prayer  
✅ Daily automatic recalculation  
✅ Complete logging  

## Configuration

Edit `config.json`:
- Set your location (latitude, longitude)
- Choose calculation method (ISNA, MWL, etc.)
- Configure azaan files for each prayer
- Set volume levels
- Choose which speakers to use

## Detailed Setup

See [setup_guide.md](setup_guide.md) for complete instructions.

## How It Works

1. **Prayer Time Calculation**: Uses the `adhan` library to calculate accurate Islamic prayer times based on your location
2. **Speaker Discovery**: Automatically finds all Google Home devices on your network
3. **Scheduling**: Schedules azaan playback at each prayer time
4. **Playback**: Casts audio to your Google Home speakers simultaneously
5. **Daily Updates**: Recalculates prayer times at midnight each day

## Requirements

- Python 3.7+
- Google Home/Chromecast devices on same WiFi
- Azaan audio files (MP3 format)

## File Structure

```
azaan/
├── azaan_player.py      # Main application
├── serve_audio.py       # HTTP server for audio files
├── config.json          # Configuration
├── requirements.txt     # Python dependencies
├── setup_guide.md       # Detailed setup guide
├── README.md           # This file
└── azaan/              # Audio files directory
    ├── default_azaan.mp3
    └── fajr_azaan.mp3
```

## Troubleshooting

**No speakers found?**
- Ensure same WiFi network
- Check firewall settings
- Run as administrator

**Audio doesn't play?**
- Verify serve_audio.py is running
- Check audio file URLs in config
- Ensure speakers aren't in DND mode

**Prayer times wrong?**
- Verify latitude/longitude
- Try different calculation method
- Check timezone setting

See [setup_guide.md](setup_guide.md) for more troubleshooting tips.

## Running 24/7

For continuous operation, consider:
- Running on a Raspberry Pi (recommended)
- Creating a system service/scheduled task
- Using a dedicated always-on computer

## License

Free to use for personal and community purposes.

---

**May Allah accept your prayers! 🤲**
