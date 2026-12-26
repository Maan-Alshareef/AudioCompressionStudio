# Audio Compression Studio

Compare three lossy coding methods on the same recording, then reconstruct each result as a WAV file. This Windows Forms application uses **C#**, **.NET Framework 4.7.2** and **NAudio**.

```mermaid
flowchart LR
    A[Audio file] --> B[16-bit PCM samples]
    B --> C{Encoder}
    C --> D[μ-law]
    C --> E[Delta modulation]
    C --> F[DPCM]
    D --> G[.cmp file]
    E --> G
    F --> G
    G --> H[Decode to WAV]
```

## Build and run

On Windows, install Visual Studio with **.NET desktop development** and the **.NET Framework 4.7.2 targeting pack**. Open the [project file](WindowsFormsApp1/WindowsFormsApp1/WindowsFormsApp1.csproj) and press **F5**. You can also open the [solution](WindowsFormsApp1/WindowsFormsApp1.slnx) in an IDE with `.slnx` support.

From a Visual Studio Developer PowerShell at the repository root:

```powershell
cd WindowsFormsApp1\WindowsFormsApp1
msbuild .\WindowsFormsApp1.csproj /p:Configuration=Release
.\bin\Release\WindowsFormsApp1.exe
```

The project references `lib\NAudio.dll` relative to the project file. Keep that directory in place. If a particular input format fails to load, start with a short PCM WAV file to avoid depending on an optional system decoder.

## Compare the encoders

Use a recording of your own voice. Load it with **Browse** or drag and drop, check the sample rate and channels, and preview it. Save each run under a different name so the files can be compared.

| Encoder | What it stores | Experiment |
| --- | --- | --- |
| μ-law | A logarithmically companded sample | Compare quiet and loud syllables at different quantization settings. |
| Delta modulation | One up/down decision relative to a running prediction | Compare a small step with a large step on a sharp transition. |
| DPCM | A quantized difference from the previous input sample | Listen for changes in reconstruction as you increase the step size. |

Use the decompression control to open each `.cmp` file and save a separate WAV. Compare playback, file sizes and the elapsed time reported by the application. Cancel interrupts processing and Reset clears the current experiment.

## Interpret the report

The compression ratio divides the **decoded 16-bit PCM size** by the complete `.cmp` file size. For example, 44,100 mono samples occupy 88,200 bytes as PCM. Each encoder in this version writes one byte per sample, including the two possible delta decisions. The file header adds a small overhead. Already compressed input such as MP3 can be smaller than the new file.

The application-specific `.cmp` format records the `ACMP` identifier, version, algorithm, audio parameters, encoder settings, sample count and payload length before the payload. Use the matching decoder to recover a WAV.

[Encoder, decoder and report logic](WindowsFormsApp1/WindowsFormsApp1/Form1.cs) · [Windows Forms layout](WindowsFormsApp1/WindowsFormsApp1/Form1.Designer.cs)
