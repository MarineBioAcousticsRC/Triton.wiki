[**HOME**](Home) > **Remoras** > [**Ship Detector**](Ship-Detector)

The Ship Detector Remora is a repository with user-friendly interfaces to detect ship passages and weather events from Long-Term Spectral Averages (LTSAs). This package was originally developed for this [Ph.D. thesis](https://upcommons.upc.edu/handle/2117/129269) and since then has been expanded for the [Sound Monitoring Project](https://sanctuaries.noaa.gov/science/monitoring/sound/) to support Marine Protected Area management, as well as additional monitoring projects.    

1. <a href="#SH1">How It Works</a>
1. <a href="#SH2">How To Use It</a>
   * <a href="#SH2a">Step 1: Add Ship Detector Remora to Triton</a>
   * <a href="#SH2b">Step 2: Create LTSA files</a>

<a name='SH1'/>

# How It Works

Events are identified from averaged spectra within a specified time bin and frequency range and aligned over time resulting in a long-term spectrogram, referred to as Long-Term Spectral Average (LTSA) which preserves the temporal-spectral resolution of the acoustic data. The LTSA is analyzed in blocks of data (windows) where the power spectral density estimates (PSD) are averaged over three frequency bands, referred to as low-, medium-, and high-frequency band. Start and end times of the ship passages and weather events are detected and stored if they meet multiple conditions with the three averaged PSDs (see Figure 1)


[![ship_freq_bands](https://user-images.githubusercontent.com/29802707/65712039-02767f00-e04b-11e9-9b42-de068273f825.png)]
(https://user-images.githubusercontent.com/29802707/65712039-02767f00-e04b-11e9-9b42-de068273f825.png)

<a name='SH2'/>

# How To Use It

<a name='SH2a'/>

### Add Ship Detector Remora to Triton