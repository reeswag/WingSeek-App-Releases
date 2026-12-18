<p align="center">
  <a href="https://github.com/reeswag/WingSeek-App-Releases/wiki">
    <img src="https://raw.githubusercontent.com/wiki/reeswag/WingSeek-App-Releases/images/wingseek-logo.png" alt="WingSeek bat logo" width="104">
  </a>
</p>

<h1 align="center">WingSeek</h1>

<p align="center">
  <strong>AI-assisted video review for bat roost surveys</strong><br>
  Free desktop app for Windows, macOS and Linux
</p>

<p align="center">
  <a href="https://github.com/reeswag/WingSeek-App-Releases/releases/latest"><img src="https://img.shields.io/badge/Download_latest_release-0D766E?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Download the latest release"></a>
  <a href="https://github.com/reeswag/WingSeek-App-Releases/wiki"><img src="https://img.shields.io/badge/User_guide-244767?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Read the user guide"></a>
</p>

<p align="center">
  <a href="https://github.com/reeswag/WingSeek-App-Releases/wiki/Installation">Installation</a> &nbsp;·&nbsp;
  <a href="https://github.com/reeswag/WingSeek-App-Releases/releases">All releases</a> &nbsp;·&nbsp;
  <a href="#best-practices">Best practices</a> &nbsp;·&nbsp;
  <a href="#research-and-citation">Research and citation</a> &nbsp;·&nbsp;
  <a href="#support-wingseek"><strong>♥ Support WingSeek</strong></a>
</p>

WingSeek scans long survey recordings for movement and highlights likely bat activity. Review each candidate in the original footage, follow its flight path and export the evidence you need for your survey.

<p align="center">
  <a href="https://github.com/reeswag/WingSeek-App-Releases/wiki/Reviewing-Detections">
    <img src="https://raw.githubusercontent.com/wiki/reeswag/WingSeek-App-Releases/images/review-window.png" width="960" alt="WingSeek Review with a selected event and a yellow flight path beneath the eaves">
  </a>
  <br>
  <sub>Review a detection in context and follow its path across the recording.</sub>
</p>

## Key features

| Workflow | What you can do |
| --- | --- |
| [Analyse footage](https://github.com/reeswag/WingSeek-App-Releases/wiki/Running-Analysis) | Process single videos or batches and use AI to prioritise likely bat events. |
| [Tune detection](https://github.com/reeswag/WingSeek-App-Releases/wiki/Motion-Tuner) | Adjust sensitivity, mask distracting movement and define watch zones. |
| [Review events](https://github.com/reeswag/WingSeek-App-Releases/wiki/Review-Workflow) | Inspect flight paths, filter by location or confidence, and add labels and notes. |
| [Export results](https://github.com/reeswag/WingSeek-App-Releases/wiki/Exporting-Results) | Save annotated clips, audio, image crops and CSV data. |
| [Fine-tune the model](https://github.com/reeswag/WingSeek-App-Releases/wiki/Model-Fine-Tuning) | Adapt the classifier to your footage using manually checked examples. |

## Support WingSeek

WingSeek is free to use. If it’s helped with your surveys, you can support the project in two ways.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <h3>Share survey clips</h3>
      <p>Confirmed bat flights and false positives both help improve the detection model.</p>
      <a href="https://github.com/reeswag/WingSeek-App-Releases/wiki/Submitting-Data"><img src="https://img.shields.io/badge/Submit_survey_clips-0D766E?style=for-the-badge" alt="Submit survey clips"></a>
    </td>
    <td width="50%" align="center" valign="top">
      <h3>Fund development</h3>
      <p>Optional contributions help cover maintenance, bug fixes and new features.</p>
      <a href="https://buymeacoffee.com/wingseek"><img src="https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=222222" alt="Buy me a coffee"></a>
    </td>
  </tr>
</table>

## Best practices

### Capture clear footage

The default motion settings were calibrated for near-infrared video. Thermal recordings may need different settings. Check a known flight in the [Motion Tuner](https://github.com/reeswag/WingSeek-App-Releases/wiki/Motion-Tuner) before processing a full survey.

WingSeek uses the silhouette of the body and wings to recognise bats in flight. Aim for a shutter speed of 1/60 s or faster, ideally faster than 1/100 s, with enough light and contrast to distinguish the bat from the background.

### Calibrate detection on your own recordings

1. Gather clips of confirmed bat activity, including known emergence events and difficult lighting conditions.
2. Check that motion detection captures the flights. Adjust sensitivity and masks if any tracks are missing.
3. If finding as many bats as possible is your priority, try a minimum bat confidence of `0.4` as a starting point. Lower it to check for missed flights and compare the extra review time before settling on a threshold.

Review candidate events manually. A recording with no high-confidence detections can still contain bats.

### Store and back up your survey

WingSeek leaves the original videos unchanged. Back them up before analysis and retain them alongside exported clips. You’ll need the originals to replay events in Review.

- Choose a fast output drive with enough free space for the image crops and detection data.
- Prefer APFS on macOS, NTFS on Windows or ext4 on Linux. Avoid exFAT for active analysis where possible.
- Enable **Archive outputs** on Home to group crops into `.tar` archives for faster copying and backup.

### Report a problem

In the packaged app, open **Preferences → Run full app diagnostic tests**. When the tests finish, choose **Export Log** and check the file for private paths or survey details before sharing it with your report. See [Updates and diagnostics](https://github.com/reeswag/WingSeek-App-Releases/wiki/Updates-and-Diagnostics).

## Research and citation

If you use WingSeek in your research, please cite the original paper.

> Rees, W. A. G., Razgour, O., & Simmons, B. I. (2026). [Scaling bat roost surveys: Automated event screening in near-infrared video](https://doi.org/10.1016/j.ecoinf.2026.104179). *Ecological Informatics, 100*, 104179.

[![Paper DOI 10.1016/j.ecoinf.2026.104179](https://img.shields.io/badge/Paper%20DOI-10.1016%2Fj.ecoinf.2026.104179-244767)](https://doi.org/10.1016/j.ecoinf.2026.104179)

[Explore the original code used in the paper →](https://github.com/reeswag/wingseek)

<p align="center">
  <a href="https://www.youtube.com/watch?v=nrwT7HKp-6Y">
    <img src="https://i.ytimg.com/vi/nrwT7HKp-6Y/hqdefault.jpg" width="480" alt="Watch William Rees explain the research behind WingSeek">
  </a>
  <br>
  <a href="https://www.youtube.com/watch?v=nrwT7HKp-6Y">▶ Scaling Bat Roost Surveys – AI-Assisted Video Review</a>
  <br>
</p>
