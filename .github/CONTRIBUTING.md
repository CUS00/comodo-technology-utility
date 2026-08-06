# How to Contribute to COMODO Technology Utility

Thank you for your interest in contributing to the **COMODO Technology Utility**! We welcome contributions from developers and IT administrators to help refine and improve our system optimization engine.

---

## 1. Testing Pre-Releases

Help us test the latest changes to the utility before they go into standard deployment. 

> **Caution:** Pre-release builds exist for testing and bug fixing. Avoid running pre-release versions on mission-critical production machines.

---

## 2. Reporting Issues

If you encounter any challenges, bugs, or unexpected behavior:

1. Navigate to the **Issues** tab in our GitHub repository: `https://github.com/CUS00/comodo-technology-utility/issues`
2. Submit a new issue detailing:
   * Windows OS version & build number.
   * Specific steps to reproduce the issue.
   * Relevant error messages or status log output.

---

## 3. Contributing Code

All pull requests (PRs) should be submitted directly against the **`main`** branch.

### Guidelines for Submitting Pull Requests:
* **One Feature Per PR:** Do not bundle multiple features or massive line-format changes into a single PR. Each feature or tweak addition must be submitted independently.
* **No Formatting Overhauls:** Avoid using automated code formatters that alter unchanged lines of code across the repository.
* **Document Tweaks & Undos:** Every added system tweak must include a corresponding undo script/function so changes can be fully reverted.
* **Function Naming Convention:** When creating new public/private functions, ensure the file name includes `WPF` or `ComodoUtil` so the script compiler can load it into the execution runspace correctly.
* **Clear Descriptions:** Briefly explain what changes you made and *why* in your Pull Request description.

---

## 4. Local Development & Testing Walkthrough

Follow these steps to set up your environment, make changes, and test locally before submitting a PR.

### Step A: Fork & Clone the Repository
1. Click **Fork** at the top right of the [COMODO Technology Utility Repository](https://github.com/CUS00/comodo-technology-utility).
2. Clone your fork locally using Git or GitHub Desktop:
   ```powershell
   git clone [https://github.com/YOUR-USERNAME/comodo-technology-utility.git](https://github.com/YOUR-USERNAME/comodo-technology-utility.git)
   cd comodo-technology-utility
