# NICE NMF to WAV Converter

Convert NICE Systems (now NICE Ltd) call recording files (.nmf) to standard WAV audio files using FFmpeg.

## Background

NICE call recording systems store audio in proprietary `.nmf` files. These files contain a 472-byte proprietary header followed by G.726LE encoded audio at 16kbps (2-bit, 8000 Hz, mono).

There is very little documentation available about this format. This repository documents the file structure and provides tools to convert NMF files to standard WAV files that can be played in any audio player.

## NMF File Structure

| Offset | Size | Description |
|--------|------|-------------|
| 0x0000 | 4 bytes | File identifier |
| 0x0004 | 4 bytes | "NICE" magic bytes (4E 49 43 45) |
| 0x0008 | 24 bytes | Metadata (timestamps, codec info) |
| 0x0020 | 4 bytes | Codec indicator (0x02 = G.726 16kbps) |
| 0x0024 | 988 bytes | Padding (0x20 / spaces) |
| 0x0400 | 2048 bytes | Null padding |
| 0x0C00 | variable | Audio data (G.726LE, 2-bit, 8000 Hz, mono) |

**Total header size: 472 bytes** (when accessed via NMFExplorer .aud export, header is 3072 bytes)

## Requirements

- [FFmpeg](https://ffmpeg.org/download.html) (version 4.0 or later)

## Quick Start

### Convert a single file

```bash
ffmpeg -skip_initial_bytes 472 -f g726le -code_size 2 -ar 8000 -ac 1 -i recording.nmf output.wav
```

### Convert with audio enhancement (recommended)

Applies a telephony band-pass filter, noise reduction, and volume boost:

```bash
ffmpeg -skip_initial_bytes 472 -f g726le -code_size 2 -ar 8000 -ac 1 -i recording.nmf -af "highpass=f=200,lowpass=f=3400,anlmdn=s=7:p=0.002:r=0.015,volume=2" output.wav
```

### Convert to MP3 (smaller file size)

```bash
ffmpeg -skip_initial_bytes 472 -f g726le -code_size 2 -ar 8000 -ac 1 -i recording.nmf -af "highpass=f=200,lowpass=f=3400,volume=2" -codec:a libmp3lame -b:a 32k output.mp3
```

## Batch Conversion

### Windows (batch script)

```batch
@echo off
setlocal enabledelayedexpansion

SET "ORIGEN=C:\path\to\nmf\files"
SET "DESTINO=C:\path\to\output"
SET "FFMPEG=C:\path\to\ffmpeg.exe"

for /r "%ORIGEN%" %%f in (*.nmf) do (
    set "FULLPATH=%%f"
    set "RELPATH=!FULLPATH:%ORIGEN%\=!"
    set "WAVREL=!RELPATH:.nmf=.wav!"
    set "WAVFULL=%DESTINO%\!WAVREL!"

    for %%d in ("!WAVFULL!") do (
        if not exist "%%~dpd" mkdir "%%~dpd" 2>nul
    )

    if not exist "!WAVFULL!" (
        echo Converting: !RELPATH!
        "%FFMPEG%" -y -skip_initial_bytes 472 -f g726le -code_size 2 -ar 8000 -ac 1 -i "%%f" -af "highpass=f=200,lowpass=f=3400,anlmdn=s=7:p=0.002:r=0.015,volume=2" "!WAVFULL!" >nul 2>&1
    )
)
echo Done.
pause
```

### PowerShell 7 (parallel conversion)

```powershell
$ORIGEN = "C:\path\to\nmf\files"
$DESTINO = "C:\path\to\output"
$FFMPEG = "C:\path\to\ffmpeg.exe"

Get-ChildItem -Path $ORIGEN -Filter "*.nmf" -Recurse -File | ForEach-Object -Parallel {
    $file = $_
    $relPath = $file.FullName.Substring($using:ORIGEN.Length + 1)
    $wavPath = Join-Path $using:DESTINO ($relPath -replace '\.nmf$', '.wav')
    $wavDir = [System.IO.Path]::GetDirectoryName($wavPath)
    
    if (!(Test-Path $wavDir)) { [System.IO.Directory]::CreateDirectory($wavDir) | Out-Null }
    
    if (!(Test-Path $wavPath)) {
        & $using:FFMPEG -y -skip_initial_bytes 472 -f g726le -code_size 2 -ar 8000 -ac 1 -i $file.FullName -af "highpass=f=200,lowpass=f=3400,anlmdn=s=7:p=0.002:r=0.015,volume=2" $wavPath 2>$null
    }
} -ThrottleLimit 4

Write-Host "Done."
```

## NMF via NMFExplorer (.aud files)

If you exported NMF files using NMFExplorer, the resulting `.aud` files have a larger header of **3072 bytes**. Use this command instead:

```bash
ffmpeg -skip_initial_bytes 3072 -f g726le -code_size 2 -ar 8000 -ac 1 -i recording.aud output.wav
```

## Audio Filter Explanation

| Filter | Purpose |
|--------|---------|
| `highpass=f=200` | Removes low-frequency hum below 200 Hz |
| `lowpass=f=3400` | Removes high-frequency noise above 3400 Hz (telephony band) |
| `anlmdn=s=7:p=0.002:r=0.015` | Non-local means noise reduction |
| `volume=2` | Doubles the volume (recordings are typically quiet) |

The `anlmdn` filter provides the best audio quality but is CPU-intensive. For faster batch processing, you can omit it with minimal quality loss:

```bash
ffmpeg -skip_initial_bytes 472 -f g726le -code_size 2 -ar 8000 -ac 1 -i recording.nmf -af "highpass=f=200,lowpass=f=3400,volume=2" output.wav
```

## Codec Details

- **Codec**: G.726LE (Little-Endian)
- **Bit rate**: 16 kbps
- **Code size**: 2 bits per sample
- **Sample rate**: 8000 Hz
- **Channels**: Mono
- **Bit packing**: Little-endian (use `g726le`, not `g726`)

## File Size Reference

| Format | Size per minute | Notes |
|--------|----------------|-------|
| .nmf (original) | ~120 KB | G.726 16kbps + header |
| .wav (converted) | ~960 KB | PCM 16-bit |
| .mp3 32kbps | ~240 KB | Good quality for voice |
| .mp3 64kbps | ~480 KB | No improvement over 32k for 8kHz source |

## NICE 2018 Export Format (.tar archives)

Later NICE exports (2017-2018) use a different format: `.tar` archives containing `.wav` files encoded in **G.723.1** along with `.xml` metadata files.

These WAV files have a valid WAV header but use the G.723.1 codec internally, so they won't play in standard players. Convert them with:

```bash
ffmpeg -i recording.wav -af "highpass=f=200,lowpass=f=3400,anlmdn=s=7:p=0.002:r=0.015,volume=2" output.wav
```

No `skip_initial_bytes` needed — FFmpeg reads the WAV header directly.

## Troubleshooting

**Audio sounds like chipmunks/sped up**: Wrong sample rate. Make sure you use `-ar 8000`.

**Audio sounds robotic/distorted**: Wrong bit packing. Make sure you use `g726le` (little-endian), not `g726`.

**Audio sounds slowed down**: Sample rate too low. Verify `-ar 8000`.

**FFmpeg says "Invalid data"**: The header offset might be wrong. Try `472` for raw .nmf files or `3072` for .aud files exported via NMFExplorer.

**Empty or silent output**: The file might be corrupted or have a different codec variant. Check the codec indicator byte at offset 0x20 in the file header.

## How This Was Discovered

The NMF format was reverse-engineered by analyzing hex dumps of the file headers, identifying the "NICE" magic bytes, determining the header size through pattern analysis, and systematically testing FFmpeg codec parameters (G.711 µ-law, A-law, G.726 variants) until finding the correct combination of G.726LE with 2-bit code size at 8000 Hz.

## License

MIT License - see [LICENSE](LICENSE) file.

## Contributing

If you find variations in the NMF format (different codec indicators, header sizes, or encoding parameters), please open an issue with a hex dump of the first 512 bytes of your file.
