The IITM Delhi emissions are provided as an excel spreadsheet, with a single page containing columned data.

The first data sheet (containing the emissions data, not the meta data) should be saved as a .csv file. The headers for each column should be edited such that they follow the format [EMISSION SPECIES]_[EMISSION SECTOR] (e.g. SO2_TRA, VOC_POW).

The csv file is converted to netcdf using the NCL ([https://www.ncl.ucar.edu/](https://www.ncl.ucar.edu/)) scripts in [https://github.com/douglowe/PROMOTE-emissions/tree/master/emission_csv_to_netcdf_conversion](https://github.com/douglowe/PROMOTE-emissions/tree/master/emission_csv_to_netcdf_conversion). The running scripts start with "MAIN_" (the other NCL scripts are libraries called by these scripts) - you should ensure that the script you use has the correct `input_sectors` and `input_var_names` for the dataset that you are processing.

The netcdf data can be processed using anthro_emiss to map it onto the model domain.

Once mapped to the model domain, WRF-Chem emission files are generated using UoM_emiss. 