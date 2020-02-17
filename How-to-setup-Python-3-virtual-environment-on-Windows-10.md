## 1. Install Python 3

Open Windows store - click to install Python 3 (Python 3.7 shown in the screenshot)

Click to install:

<img width="511" alt="Screen Shot 2020-02-15 at 3 32 11 PM" src="https://user-images.githubusercontent.com/595772/74595121-dd8ba400-500b-11ea-95eb-e4fdd5de4e25.png">

## 2. Run PowerShell as Administrator:

See: https://www.top-password.com/blog/5-ways-to-run-powershell-as-administrator-in-windows-10/

<img width="426" alt="Screen Shot 2020-02-15 at 3 44 33 PM" src="https://user-images.githubusercontent.com/595772/74595088-8980bf80-500b-11ea-9464-51e540561589.png">

Choose Yes:

<img width="230" alt="Screen Shot 2020-02-15 at 3 47 13 PM" src="https://user-images.githubusercontent.com/595772/74595094-99000880-500b-11ea-8f57-7418f3abffdc.png">

Type `python` or `python3` will enter the Python 3 shell, use `exit()` to quit the shell:

<img width="429" alt="Screen Shot 2020-02-15 at 3 34 57 PM" src="https://user-images.githubusercontent.com/595772/74595133-03b14400-500c-11ea-8ea6-c3912ecc4ced.png">

## 3. Create Virtual Environment

**NOTE**: you have to run `Set-ExecutionPolicy Unrestricted -Force` in PowerShell to make this step work (https://stackoverflow.com/questions/18713086/virtualenv-wont-activate-on-windows):

I switched to my user home directory and created a folder named "python-project" and use the following commands to create, activate, deactivate the virtual environment:

```
python3 -m venv venv
 .\venv\Scripts\Activate.ps1
deactivate
```

<img width="436" alt="Screen Shot 2020-02-15 at 3 52 52 PM" src="https://user-images.githubusercontent.com/595772/74595221-d5803400-500c-11ea-97a6-5b1b35a4af97.png">

Done!