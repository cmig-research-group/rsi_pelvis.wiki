# MRI data and its organization
This software is designed to ingest MRI data as one or more sets of DICOM files and generate RSI results as .mgz and .mat files. The prescribed method for file organization is a hierarchy of directories that describes who the data belongs to, when the data was acquired, and which series the data came from:
* Subject name
  * Date of scan
     * Series description  

It's OK if your data isn't organized this way, but there are different approaches to processing the data depending on how it's organized. 

If you want to organize a set of DICOM files this way, you can use the `unpack_data` function.
