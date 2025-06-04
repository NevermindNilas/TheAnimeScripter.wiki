Whilst TAS should typically download the backend automatically, due to Github's innate resource limitations this process can fail.
For this purpose I've created a step by step tutorial on how to do it automatically yourself.

## Installation Steps

1. **Download the Release**
   - Download the **Windows or Linux release** from [here](https://github.com/NevermindNilas/TheAnimeScripter/releases).

2. **Access the AppData Folder**
   - Navigate to the following directory on your computer:
     ```
     %APPDATA%\Roaming\
     ```

3. **Create Folders**
   - In the `Roaming` directory, create a folder named `TheAnimeScripter`.
   - Inside the newly created `TheAnimeScripter` folder, create another folder named `TAS-Portable`.

4. **Extract the Files**
   - Extract the contents of the downloaded file into the `TAS-Portable` folder.

5. **Install the dependencies***
   - Open a terminal inside the folder and run `.\python.exe .\main.py --download_requirements`

## Need Help?
If you run into any issues or need further assistance, don’t hesitate to reach out!
