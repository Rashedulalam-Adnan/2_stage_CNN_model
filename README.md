# Two-stage CNN for aerosol droplet pH analysis

This notebook accompanies the aerosol droplet pH manuscript prepared for ACS Applied Nano Materials. The workflow uses surface-enhanced Raman scattering (SERS) spectra. A CNN classifier screens spectra for noise, and a CNN regressor estimates pH from valid spectra.

## Run in Google Colab

Open `2_stage_CNNmodel_modle.ipynb` in Google Colab. The notebook uses TensorFlow/Keras, NumPy, pandas, Matplotlib, and scikit-learn. Reading XLSX files through pandas also requires openpyxl.

Place the following headerless CSV files in `/content`, or set `folderPath` in your working copy to the folder containing the inputs.

| File | Contents |
| --- | --- |
| `x_train_raman_21_6_25_wnoise.csv` | Training spectra, one spectrum per row |
| `y_train_raman_21_6_25_wnoise.csv` | Training labels aligned with the training spectra |
| `x_test_raman_21_6_25_wnoise.csv` | Test spectra, one spectrum per row |
| `y_test_raman_21_6_25_wnoise.csv` | Test labels aligned with the test spectra |
| `x_test_raman_30_5_25_denoise_droplet1.csv` | Input for the final droplet example, one spectrum per column because the cell transposes the input |

Labels use measured pH for valid spectra and `-2` for noise. New spectra must have the same feature count and ordering as the training spectra.

Run the setup, data-loading, and model-definition cells, then train both the classifier and the regressor. The optional Excel inference cells appear before the regressor-training cell. Run those inference cells after both models are trained. Set `new_excel_filename` in your working copy to the name of your headerless XLSX file with one spectrum per row.

The final cell includes a screening example that uses the training spectra and a separate droplet example that calls the regressor directly. The lines that calculate test MAE and R² are commented out.

The archive contains the original notebook and this README. The input datasets are required to rerun the corresponding examples and are distributed separately if made available by the authors.
