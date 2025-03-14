### Requirements:

- VS Code 1.64.0 or greater
- Python extension for VS Code
- Kedro Project >= 0.19

### Pre-requisite:

- The extension requires `bootstrap_project` in Kedro. You need to ensure that you can run `kedro run` without encountering any immediate errors; otherwise, you may experience a server panic error.
- Select the correct Python interpreter that you use to run the Kedro project by pressing `Shift + Cmd + P`, typing “Python: Select Interpreter,” and hitting Enter.

### Setup:

### **For Installing the `.vsix` File**

#### **Method 1: Using VSCode UI**
1. **Open VSCode** on your machine.
2. **Go to the Extensions View**:
   - Click on the **Extensions** icon on the left sidebar (or press `Ctrl + Shift + X` / `Cmd + Shift + X` on Mac).
3. **Click on the "More Actions" (`...`) Button** at the top right of the Extensions panel.
4. Select **"Install from VSIX..."**.
5. **Browse to the `.vsix` file** provided for testing and select it.
6. Wait for the installation to complete, then **reload VSCode** if prompted.

---

#### **Method 2: Using Command Line (For Advanced Users)**
1. Open a **terminal/command prompt**.
2. Run the following command:
   ```sh
   code --install-extension path/to/your-extension.vsix
3. Restart VSCode if necessary.
- Restart the extension or VSCode window by pressing `Shift + Cmd + P`, typing ‘Developer: Reload Window,’ and hitting Enter.
- If you are using the Kedro extension for the first time, note that it will only activate when you open a `.yml` or `.py` file in the editor.


### Check:

- To check if the Kedro extension is running properly, navigate to `Output` and select `Kedro` from the drop-down menu.
- It may provide hints and report errors. If errors appear, press `Cmd + Shift + P` to open the VSCode command palette and search for Kedro: Restart Server.
- If there are no errors, open a `pipeline.py` file from your Kedro project and hover over any input or output values to see their details.
- <img width="600" alt="Screenshot 2024-09-20 at 10 01 16 a m" src="https://github.com/user-attachments/assets/4b286386-8202-4e75-a488-87f626a4c3ec">

### Walkthrough
- ![vsc-walkt](https://github.com/user-attachments/assets/01582013-091a-440a-ba48-a7c91baf320d)


### Visualize:

- To visualize the Kedro pipeline, press `Shift + Cmd + P`, type ‘Kedro: Run Kedro Viz,’ and hit Enter.

### Test:

- If you do not have Kedro-Viz `11.0.0` installed in your virtual environment, you will be prompted to install it.
- <img width="264" alt="Screenshot 2025-03-14 at 11 30 51 a m" src="https://github.com/user-attachments/assets/17f744a9-c854-42f4-8f62-163e48872bcb" />
- If you click on “Install,” you will see a loader notification while the installation is in progress.
- <img width="360" alt="Screenshot 2024-09-20 at 11 13 47 a m" src="https://github.com/user-attachments/assets/a7243b29-8da5-4730-9e02-a6cb67aaa751">
- Once installation is complete, the Kedro-Viz flowchart will appear.
- If you click “Cancel,” a notification will appear, and the operation will be canceled.
- <img width="360" alt="Screenshot 2024-09-20 at 11 17 44 a m" src="https://github.com/user-attachments/assets/036cd3d5-fcd4-41f7-8135-d1865950f33c">  