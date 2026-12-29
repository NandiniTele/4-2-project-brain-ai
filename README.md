# BrainAI — Neural Link 3D EEG Workspace

- **Maintainer:** nandinitele ([@nandinitele](https://github.com/nandinitele))
- **Email:** nandinitele44@gmail.com
- **Repository:** [github.com/nandinitele/BrainAI](https://github.com/nandinitele/BrainAI)
- **License:** Apache License 2.0 (see [LICENSE](LICENSE))

This research prototype builds on the [Brain–AI Hybrid Interface](https://github.com/NandiniTele/Brain-AI-Hybrid-Interface-for-Human-AI-Interaction) project. The current implementation lives in `backend` and `frontend`. The previous reports, weights, experiments, `UPSTREAM_README.md` and `backend/archive` document the earlier version and its different methods.

## Try it in Windows

1. Clone this repository (`git clone https://github.com/nandinitele/BrainAI.git`) or extract the archive if needed. For a no-install preview, open **Neural-Link-3D.html** in Edge or Chrome. The file contains precomputed predictions for the first 12 seconds of each of 15 actual recordings. Choose a recording, pause, compare Raw and Filtered traces, or save the recent history as CSV. It does no live inference.
2. For the complete recordings and new predictions, double-click **Start-BrainAI.cmd**. The launcher checks `.venv` (or an existing workspace environment) and uses `uv` or Python to install the packages on first launch. This may need internet access. Python 3.12 is recommended. Keep the terminal open, then visit [the dashboard](http://127.0.0.1:8000/dashboard/) (if port 8000 is occupied, the launcher automatically selects an available local port and prints the URL). Press Ctrl+C in that terminal to stop.
3. Compare the reference task with the highest-scoring predicted class. Switch recordings to test another participant. Add a simulated blink, muscle noise, mains interference or pink noise. The History tab keeps the latest windows across recording changes for this page session. The offline preview uses clean replay settings and cannot inject artifacts.
4. The info button next to **Integrated Gradients** shows the largest signed Integrated Gradients contributions from the training-fold mean to the selected class logit. Positive values support the score. Negative values reduce it. The integration error measures the gap between summed contributions and the logit change. These are model explanations, with no causal interpretation.
5. **Evaluation** reports non-overlapping test windows. The rolling display advances by 0.25 s per update for a two-second window. Overlapping replay predictions are excluded from evaluation. CSV exports include up to 1,000 recent predictions from the current browser session. The local server also logs predictions to `backend/telemetry.db`.

### Explore the atlas

- Select a contact, waveform row or contribution bar. The selected channel appears in orange on the atlas, signal monitor and recording timeline. The settings gear lets you choose any of the 19 electrodes.
- Drag to orbit, scroll to zoom, or select a camera angle below the brain. The controls at the top enable automatic orbit, reset, layers and an expanded atlas. Press **R** to reset or **F** to expand. Escape restores the split view.
- Use **Layers** to separate contacts, inspect the surface mesh, switch labels, show the translucent cap or cut through the hemispheres. The cutaway clips a surface mesh and does not show internal scan slices. The dimensional scale is for the reference model.
- **Signal pulse** follows the selected channel amplitude at the white cursor. **Sensor activity** enables optional halos from the filtered, standardized RMS over approximately 125 ms around the cursor. These are scalp channel observations on a shared anatomical template. Electrode locations are approximate and do not localize neural sources.
- Select **Band power** for the full window's quality, relative band shares and illustrative spectral ratios. The mini spectrum shows square-root mean power per bin group for the selected filtered channel. The classifier and attributions use all 19 filtered channels even when viewing raw signals.
- Click or drag the recording rail to seek. The shaded span covers the two-second analysis window. Use the +/- timeline controls to zoom and Space to pause or resume. At the end, playback loops. Offline seeks snap to the nearest available 0.25-second step.
- WebGL displays the anatomical surface and metallic contact stacks. If unavailable, a software renderer projects the same triangles, with simpler lighting, contacts and slower camera movement. Both versions use the operating system's reduced motion preference.

The built-in dashboard runs without Node. This is a single-user local development app with shared replay settings. Keep it on loopback. The upstream authentication defaults are for demonstrations. Change the environment credentials and JWT secret before any shared deployment.
