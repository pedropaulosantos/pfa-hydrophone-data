# Hydrophone data for *Acoustic effects during pulsed field ablation: measurement and control of bubble and void formation*

Raw oscilloscope traces underlying Figures 1b, 2a, 2b and 2c of:

**Acoustic effects during pulsed field ablation: measurement and control of bubble and void formation**


Zaid S. Salameh<sup>1</sup>, Pedro P. Santos<sup>1,2</sup>, Nyah Ebanks<sup>1</sup>, Adeoye O. Olomodosi<sup>1</sup>, Brooks Lindsey<sup>1</sup>, Rafael V. Davalos<sup>1</sup>

<sup>1</sup>Wallace H. Coulter Department of Biomedical Engineering, Georgia Institute of Technology — Emory University, Atlanta, Georgia, USA

<sup>2</sup>School of Electrical Engineering, Georgia Institute of Technology, Atlanta, Georgia, USA


## Acquisition

| | |
|---|---|
| Instrument | Teledyne LeCroy WaveSurfer 4024HD |
| Sample rate | 1.25 GS/s (8 ns per sample) |
| Record length | 10.0 ms (1,250,002 samples per trace) |
| Vertical resolution | 8-bit (traces saved in LeCroy byte format) |

### Channels

Every condition is captured on two channels, saved as two files per shot:

| File prefix | Signal | Units in file |
|---|---|---|
| `C1--*` | Hydrophone output | V |
| `C2--*` | PFA Current | A |

## Directory layout

```
figure 1b/fig 1b <width> <mono|bi>/   13 conditions
figure 2a&b/<voltage>&<current>/       3 conditions
figure 2c/<width>/                     4 conditions
```

200 `.trc` files total, ~240 MB.

## Reading the files

`.trc` is Teledyne LeCroy's binary waveform format. The header (`WAVEDESC`)
carries the vertical gain/offset and horizontal interval needed to convert the
stored integers to volts and seconds; both readers below do that for you.

**Python** — `lecroyscope`, available via [pip](https://pypi.org/project/lecroyscope/):

```bash
pip install lecroyscope
```

```python
from lecroyscope import Trace

trace = Trace("figure 2c/25us/C1--20251023_hydrophone_t9--00000.trc")
t = trace.time      # seconds
v = trace.voltage   # volts
```


**MATLAB** — `ReadLeCroyBinaryWaveform.m`, available from the
[MATLAB Central File Exchange](https://www.mathworks.com/matlabcentral/fileexchange/26375-readlecroybinarywaveform-m):

```matlab
[wave, header] = ReadLeCroyBinaryWaveform( ...
    'figure 2c/25us/C1--20251023_hydrophone_t9--00000.trc');
plot(wave.x, wave.y)   % seconds vs. volts
```

## Citation

If you use this data, please cite the paper:

> Salameh, Z. S., Santos, P. P., Ebanks, N., Olomodosi, A. O., Lindsey, B., &
> Davalos, R. V. Acoustic effects during pulsed field ablation: measurement and
> control of bubble and void formation.

*The journal and DOI will be added here once the paper is accepted.*

And, if you are citing the data specifically:

> Salameh, Z. S., Santos, P. P., Ebanks, N., Olomodosi, A. O., Lindsey, B., &
> Davalos, R. V. (2026). *Hydrophone data for "Acoustic effects during pulsed
> field ablation: measurement and control of bubble and void formation"*
> [Data set]. GitHub. https://github.com/pedropaulosantos/pfa-hydrophone-data

## License

The data in this repository is released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — see [LICENSE](LICENSE).
You may share and adapt it for any purpose, including commercially, provided you
give appropriate credit — see [Citation](#citation) above.
