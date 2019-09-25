**[[HOME|Home]]** > **[[QUICK SETUP|Quick-Setup]]**

1. <a href="#S1">**Download Triton Software**</a>
1. <a href="#S2">**Add Triton to MATLAB**</a>
1. <a href="#S3">**Launch Triton**</a>

<a name='S1'/>

### Step 1: Download Triton Software
Download or clone Triton repository from [Marine Bioacoustics Research Collective GitHub](https://github.com/MarineBioAcousticsRC/Triton) page. Click **Clone or download** and copy your GitHub link

![download_triton](https://user-images.githubusercontent.com/29802707/65647254-f808a680-dfb2-11e9-8723-37c65816fc84.png)

<a name='S2'/>

### Step 2: Add Triton to MATLAB

Start MATLAB and set path to include Triton's folders by using the **Set Path** option in MATLAB's home tab:

![Set Path](https://user-images.githubusercontent.com/30326591/58836193-f6366400-860c-11e9-9246-99880273a26a.PNG)

<a name='S3'/>

### Step 3: Launch Triton

Invoke Triton using the MATLAB Command Window as follows:
```bash
> triton
```

and three window panels will be displayed: _Plot_, _Control_, and _Message_.

![triton](https://user-images.githubusercontent.com/29802707/65647847-df00f500-dfb4-11e9-80da-95bbd4fc3b08.png)

* **Plot Window** (Right) - Displays plots of acoustic time series, spectra, spectrograms, and Long-Term Spectral Average (LTSA).
* **Message Window** (Lower Left) – Displays information and warnings from users‟ actions such as Plot Window cursor location along with selected data values.
* **Control Window** (Upper Left) – Controls plotting parameters for Plot Window and various file functions.