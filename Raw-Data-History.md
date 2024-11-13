# Historisation
In order to keep the historic data, all raw files extracted from the different source APIs in FUAM will be stored in the Files section of FUAM_Lakehouse. This gives us the possibility to enhance future solutions with data we might not have extracted into the delta tables right now. 
All files are put into the following structure:
Files
- History
  - Topic <- This can have multiple levels (e.g. Gateway Logs)
    - Year
      - Month
        - Day

Here is an example of the folder structure for Active Items:

![image](https://github.com/user-attachments/assets/790eba5a-d831-4c76-a31b-dba2076f3c39)
