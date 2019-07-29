<p align="center">
  <a href="" rel="noopener">
 <img width=200px height=200px src="https://i.imgur.com/XXOE0B4.png" alt="CTQA logo"></a>
</p>

<h3 align="center">CTQA</h3>

<div align="center">

  [![Stars](https://img.shields.io/github/stars/brikwerk/ctqa.svg)]() 
  [![GitHub Issues](https://img.shields.io/github/issues/brikwerk/ctqa.svg)](https://github.com/brikwerk/ctqa/issues)
  [![GitHub Pull Requests](https://img.shields.io/github/issues-pr/brikwerk/ctqa.svg)](https://github.com/brikwerk/ctqa/pulls)
  [![License](https://img.shields.io/badge/license-MIT-blue.svg)](/LICENSE)

</div>

---

<p align="center"> This utility aims to perform automated QA testing on CT machines for technologists.
    <br><br>
</p>

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/hVLmu1X.png" alt="CTQA Demo Image"></a>
</p>

## What is CTQA?

During the day-to-day operation of a CT machine, QA tests with a standardized phantom are usually performed to ensure images taken are accurate and artefact free. These QA tests, however, take time away from the technologist and can involve a factor of human error.

This utility aims to perform QA testing for the technologist. CTQA specializes in identifying the position of a phantom within an image and taking homogeneity measurements specific to the vendor. These measurements are tracked over time and any deviations are sent as notifications to the relevant parties.

Other Features Include:
+ Automated Phantom detection
+ Automated Homogeneity Testing
+ Homogeneity Value Drift Prediction
+ Notifications and Reports through email or a custom method
+ Configurable homogeneity value limits
+ Daily and Weekly Reports
+ Subscribe to specific notification levels (Eg: Failures and Warnings only)
