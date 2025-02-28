<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SciAnalysis Wiki</h1>
<h2>Overview</h2>
<p>SciAnalysis is a Python-based framework for batch processing of X-ray scattering data and other image-based scientific analyses. Developed primarily by Kevin G. Yager and maintained by the Center for Functional Nanomaterials at Brookhaven National Laboratory, SciAnalysis provides tools for automated data reduction, calibration, and visualization.</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#installation">Installation</a></li>
<li><a href="https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#codebase-structure">Codebase Structure</a></li>
<li><a href="https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#core-functions-and-classes">Core Functions and Classes</a></li>
<li><a href="https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#basic-usage-with-examples">Basic Usage with Examples</a></li>
<li><a href="https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#advanced-customization">Advanced Customization</a></li>
<li><a href="https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#troubleshooting">Troubleshooting</a></li>
<li><a href="https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#contributing">Contributing</a></li>
<li><a href="https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#license">License</a></li>
<li><a href="https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#contact">Contact</a></li>
</ul>
<hr>
<h2>Installation</h2>
<h3>Requirements</h3>
<ul>
<li>Python 3.7+</li>
<li>Git</li>
<li>Required Python packages: <code inline="">numpy</code>, <code inline="">matplotlib</code>, <code inline="">scipy</code>, <code inline="">h5py</code>, <code inline="">lmfit</code></li>
</ul>
<h3>Steps</h3>
<ol>
<li>Install Python from <a href="https://www.python.org/downloads/">python.org</a>.</li>
<li>Install Git from <a href="https://gitforwindows.org/">gitforwindows.org</a>.</li>
<li>Clone the repository:
<pre><code class="language-sh">git clone https://github.com/CFN-SoftBio/SciAnalysis.git
cd SciAnalysis
</code></pre>
</li>
<li>Install dependencies:
<pre><code class="language-sh">pip install -r requirements.txt
python setup.py install
</code></pre>
</li>
<li>Verify installation:
<pre><code class="language-sh">python -c "import SciAnalysis; print(SciAnalysis.__version__)"
</code></pre>
</li>
</ol>
<hr>
<h2>Codebase Structure</h2>
<pre><code>SciAnalysis/
├── Base.py            # Core utilities
├── Data.py            # Data processing classes
├── Fit.py             # Curve fitting utilities
├── IO_HDF.py          # HDF5 file I/O handling
├── XSAnalysis/        # X-ray scattering analysis
│   ├── Data.py        # Handles scattering image data
│   ├── Protocols.py   # Analysis protocols
│   ├── masks/         # Detector masks
└── examples/          # Sample scripts for running analyses
</code></pre>
<hr>
<h2>Core Functions and Classes</h2>
<h3>Data Handling</h3>
<h4><code inline="">Data2DScattering</code></h4>
<pre><code class="language-python">from SciAnalysis.XSAnalysis.Data import Data2DScattering
image_data = Data2DScattering('sample.tiff')
</code></pre>
<h3>Calibration</h3>
<h4><code inline="">Calibration</code></h4>
<pre><code class="language-python">from SciAnalysis.XSAnalysis.Tools import Calibration
calib = Calibration(wavelength_A=0.770088)
calib.set_beam_position(391, 549)
</code></pre>
<h3>Protocols</h3>
<h4><code inline="">ProcessorXS</code></h4>
<pre><code class="language-python">from SciAnalysis.XSAnalysis import Protocols
process = Protocols.ProcessorXS(load_args={'calibration': calib}, run_args={'verbosity': 3})
</code></pre>
<hr>
<h2>Basic Usage with Examples</h2>
<h3>Load Data</h3>
<pre><code class="language-python">from SciAnalysis.XSAnalysis.Data import Data2DScattering
image_data = Data2DScattering('sample.tiff')
image_data.plot(show=True)
</code></pre>
<h3>Perform Calibration</h3>
<pre><code class="language-python">from SciAnalysis.XSAnalysis.Tools import Calibration
calib = Calibration(wavelength_A=0.770088)
calib.set_beam_position(391, 549)
</code></pre>
<h3>Run a Protocol</h3>
<pre><code class="language-python">from SciAnalysis.XSAnalysis import Protocols
process = Protocols.ProcessorXS(load_args={'calibration': calib}, run_args={'verbosity': 3})
image_data = process.load('sample.tiff')
process.run([image_data], [Protocols.circular_average()], output_dir='output/')
</code></pre>
<hr>
<h2>Advanced Customization</h2>
<h3>Create Custom Pipelines</h3>
<pre><code class="language-python">from SciAnalysis.XSAnalysis import Protocols
class MyCustomProtocol(Protocols.circular_average_q2I):
    def run(self, data, output_dir, **kwargs):
        results = super().run(data, output_dir, **kwargs)
        return results
</code></pre>
<hr>
<h2>Troubleshooting</h2>

Error | Solution
-- | --
ModuleNotFoundError: No module named 'SciAnalysis' | Ensure SciAnalysis is installed correctly.
FileNotFoundError: No such file or directory | Check the path of input files.


<hr>
<h2>Contributing</h2>
<ul>
<li>Fork the repository on GitHub.</li>
<li>Make changes and submit a pull request.</li>
<li>Follow PEP8 style guidelines.</li>
</ul>
<hr>
<h2>License</h2>
<p>SciAnalysis is open-source and licensed under Brookhaven Science Associates License.</p>
<hr>
<h2>Contact</h2>
<p>For issues, contact the maintainers via <a href="https://github.com/CFN-SoftBio/SciAnalysis/issues">GitHub Issues</a>.</p>
<hr>
<h2>Disclaimer</h2>
<p>This Wiki page was generated by GPT models. While efforts have been made to ensure accuracy, ChatGPT can make mistakes. Please verify important information and refer to official SciAnalysis documentation or consult experts for critical use cases.</p></body></html><!--EndFragment-->
</body>
</html># SciAnalysis Wiki

## Overview
SciAnalysis is a Python-based framework for batch processing of X-ray scattering data and other image-based scientific analyses. Developed primarily by Kevin G. Yager and maintained by the Center for Functional Nanomaterials at Brookhaven National Laboratory, SciAnalysis provides tools for automated data reduction, calibration, and visualization.

## Table of Contents
- [[Installation](https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#installation)](#installation)
- [[Codebase Structure](https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#codebase-structure)](#codebase-structure)
- [[Core Functions and Classes](https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#core-functions-and-classes)](#core-functions-and-classes)
- [[Basic Usage with Examples](https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#basic-usage-with-examples)](#basic-usage-with-examples)
- [[Advanced Customization](https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#advanced-customization)](#advanced-customization)
- [[Troubleshooting](https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#troubleshooting)](#troubleshooting)
- [[Contributing](https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#contributing)](#contributing)
- [[License](https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#license)](#license)
- [[Contact](https://chatgpt.com/g/g-67b88a7cbd9c81919e3141a64d11cf5f-scianalysis-agent/c/67c1e4ad-0088-8011-bfe0-82707e6c515d#contact)](#contact)

---

## Installation

### Requirements
- Python 3.7+
- Git
- Required Python packages: `numpy`, `matplotlib`, `scipy`, `h5py`, `lmfit`

### Steps
1. Install Python from [[python.org](https://www.python.org/downloads/)](https://www.python.org/downloads/).
2. Install Git from [[gitforwindows.org](https://gitforwindows.org/)](https://gitforwindows.org/).
3. Clone the repository:
   ```sh
   git clone https://github.com/CFN-SoftBio/SciAnalysis.git
   cd SciAnalysis
   ```
4. Install dependencies:
   ```sh
   pip install -r requirements.txt
   python setup.py install
   ```
5. Verify installation:
   ```sh
   python -c "import SciAnalysis; print(SciAnalysis.__version__)"
   ```

---

## Codebase Structure
```
SciAnalysis/
├── Base.py            # Core utilities
├── Data.py            # Data processing classes
├── Fit.py             # Curve fitting utilities
├── IO_HDF.py          # HDF5 file I/O handling
├── XSAnalysis/        # X-ray scattering analysis
│   ├── Data.py        # Handles scattering image data
│   ├── Protocols.py   # Analysis protocols
│   ├── masks/         # Detector masks
└── examples/          # Sample scripts for running analyses
```

---

## Core Functions and Classes

### Data Handling
#### `Data2DScattering`
```python
from SciAnalysis.XSAnalysis.Data import Data2DScattering
image_data = Data2DScattering('sample.tiff')
```

### Calibration
#### `Calibration`
```python
from SciAnalysis.XSAnalysis.Tools import Calibration
calib = Calibration(wavelength_A=0.770088)
calib.set_beam_position(391, 549)
```

### Protocols
#### `ProcessorXS`
```python
from SciAnalysis.XSAnalysis import Protocols
process = Protocols.ProcessorXS(load_args={'calibration': calib}, run_args={'verbosity': 3})
```

---

## Basic Usage with Examples

### Load Data
```python
from SciAnalysis.XSAnalysis.Data import Data2DScattering
image_data = Data2DScattering('sample.tiff')
image_data.plot(show=True)
```

### Perform Calibration
```python
from SciAnalysis.XSAnalysis.Tools import Calibration
calib = Calibration(wavelength_A=0.770088)
calib.set_beam_position(391, 549)
```

### Run a Protocol
```python
from SciAnalysis.XSAnalysis import Protocols
process = Protocols.ProcessorXS(load_args={'calibration': calib}, run_args={'verbosity': 3})
image_data = process.load('sample.tiff')
process.run([image_data], [Protocols.circular_average()], output_dir='output/')
```

---

## Advanced Customization

### Create Custom Pipelines
```python
from SciAnalysis.XSAnalysis import Protocols
class MyCustomProtocol(Protocols.circular_average_q2I):
    def run(self, data, output_dir, **kwargs):
        results = super().run(data, output_dir, **kwargs)
        return results
```

---

## Troubleshooting

| Error | Solution |
|--------|------------|
| `ModuleNotFoundError: No module named 'SciAnalysis'` | Ensure SciAnalysis is installed correctly. |
| `FileNotFoundError: No such file or directory` | Check the path of input files. |

---

## Contributing
- Fork the repository on GitHub.
- Make changes and submit a pull request.
- Follow PEP8 style guidelines.

---

## License
SciAnalysis is open-source and licensed under Brookhaven Science Associates License.

---

## Contact
For issues, contact the maintainers via [[GitHub Issues](https://github.com/CFN-SoftBio/SciAnalysis/issues)](https://github.com/CFN-SoftBio/SciAnalysis/issues).

---

## Disclaimer
This Wiki page was generated by GPT models. While efforts have been made to ensure accuracy, ChatGPT can make mistakes. Please verify important information and refer to official SciAnalysis documentation or consult experts for critical use cases.