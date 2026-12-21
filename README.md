# Embedded Hardware-based EIS Analysis with Automated Noise Reduction

Arduino code for noise reduction in electrochemical impedance spectroscopy (EIS) data and
parameter identification of the Randles (R-RC, 2R-1C) equivalent circuit, executed entirely
on a microcontroller.

The code accompanies the paper:

> M. Simić, M. Medić, M. Radovanović, V. Risojević, P. Bulić, "Noise Reduction with Recursive
> Filtering for More Accurate Parameter Identification of Electrochemical Sources and
> Interfaces," *Sensors*, vol. 25, no. 12, 3669, 2025.
> https://doi.org/10.3390/s25123669

## Method

The circuit consists of Rs in series with the parallel connection of Rp and Cp. The filter
coefficient w is swept from 0 to 1 in steps of 0.01. For each w:

1. The measured resistance R and reactance X are filtered recursively:
   `Rf[i] = w*R[i] + (1 - w)*Rf[i-1]`, and in the same way for X.
2. The point with the largest |Xf| gives ω0, R0 and X0 (X0 < 0).
3. The parameters follow in closed form:
   `Rs = R0 + X0`, `Rp = -2*X0`, `Cp = 1/(Rp*ω0)`.
4. The error is the sum of the RMSE of R and the RMSE of X between the model and the
   measured (unfiltered) data.

The w with the smallest error is selected automatically, together with its Rs, Rp and Cp.
No initial values or manual filter tuning are needed.

In the code, w is the variable `alpha`; the array `w[]` holds the angular frequencies.

## Repository structure

| Path | Content |
|---|---|
| `arduino_implementation/arduino_implementation.ino` | Complete sketch, including the test dataset |
| `CITATION.cff` | Citation metadata |
| `LICENSE` | MIT License |

## Usage

1. Open `arduino_implementation/arduino_implementation.ino` in the Arduino IDE.
2. Select the board. The paper used an Arduino Nano Every (ATmega4809, 20 MHz).
3. Upload the sketch and open the Serial Monitor at 9600 baud.

No external libraries are required.

## Expected output

The built-in dataset is synthetic: 100 linearly spaced points from 1 kHz to 100 kHz with
1 % noise.

| Parameter | Set | Estimated |
|---|---|---|
| Rs (Ω) | 220.00 | 205.62 |
| Rp (Ω) | 1000.00 | 1004.30 |
| Cp (nF) | 3.30 | 3.17 |

The selected filter coefficient is w = 0.81. The execution time reported in the paper is
2.79 s; it depends on the board.

## Using your own data

Replace the arrays `freq` (Hz), `R` (Ω) and `X` (Ω), and set `N` to the number of points.

- X is the imaginary part of the impedance and must be negative for capacitive behavior.
- Points must be ordered by frequency, and the measured range must include the maximum of |X|.
- `R1`, `R2` and `C2` are only printed as reference values and do not affect the estimation.

## Citation

If you use this code, please cite the paper:

```bibtex
@article{Simic2025NoiseReduction,
  author  = {Simi{\'c}, Mitar and Medi{\'c}, Milan and Radovanovi{\'c}, Milan and Risojevi{\'c}, Vladimir and Buli{\'c}, Patricio},
  title   = {Noise Reduction with Recursive Filtering for More Accurate Parameter Identification of Electrochemical Sources and Interfaces},
  journal = {Sensors},
  year    = {2025},
  volume  = {25},
  number  = {12},
  pages   = {3669},
  doi     = {10.3390/s25123669}
}
```

## License

The code is released under the MIT License, see [LICENSE](LICENSE).
