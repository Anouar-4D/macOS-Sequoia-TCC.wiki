
This guide will help you set up your Mac to run a Python script (setuuid.py) that regenerates the UUID of 4D Client application executables. The script updates the UUID in Mach-O files (macOS executables), which is useful for distinguishing different builds of your 4D Client applications. Follow these steps to install the required tools, configure your environment, and run the script.

# Prerequisites
* A Mac computer running macOS (any recent version, e.g., macOS 12 Monterey or later).
* An internet connection for downloading tools and dependencies.
* A 4D application executable (e.g., inside an .app bundle like YourApp.app/Contents/MacOS/YourApp).
* Basic familiarity with the Terminal app (found in Applications > Utilities > Terminal).

# Step 1: Install Homebrew (Package Manager)
Homebrew is a package manager for macOS that simplifies installing software like Python. If it’s already installed, we’ll update it.

### Open Terminal:
Launch the Terminal app.
### Check for Homebrew:
Run:
    brew --version

If you see a version (e.g., Homebrew 4.4.23), skip to Step 2 If not, proceed.
### Install Homebrew:
Run:


    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

Follow the prompts (press RETURN when asked, enter your password if requested).
After installation, Homebrew will suggest commands to add it to your PATH. Run them:

    echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc

    eval "$(/opt/homebrew/bin/brew shellenv)"

Note: If you use a different shell (e.g., Bash), replace .zshrc with .bash_profile.

### Update Homebrew:
Ensure Homebrew is up-to-date:

Run: 
    brew update

# Step 2: Install Python

We’ll use Homebrew to install the latest stable Python version, ensuring compatibility with the script.
### Check for Python:
Run:

    /opt/homebrew/bin/python3 --version

If it shows a version (e.g., Python 3.13.2), skip to next Step . If not, proceed.

### Install Python:

Run:

    brew install python

This installs Python 3 (e.g., 3.13.2 as of March 2025) to /opt/homebrew/bin/python3.
### Verify Python:
Run:

    /opt/homebrew/bin/python3 --version

Confirm it’s installed (e.g., Python 3.13.2)

# Step 3: Set Up a Virtual Environment

To avoid conflicts with other Python projects, we’ll create a virtual environment for the script’s dependencies.

### Create a Virtual Environment:

Choose a directory for your virtual environment (e.g., ~/myenv). Run:

    /opt/homebrew/bin/python3 -m venv ~/myenv

This creates a folder named myenv in your home directory (/Users/yourusername/myenv). You can name it anything (e.g., PyTools)
Activate the Virtual Environment:

Run:

    source ~/myenv/bin/activate

Your Terminal prompt should change (e.g., (myenv) %), indicating the virtual environment is active.


# Step 4: Install the lief Library

The script requires the lief library to modify Mach-O files.

Install lief:
With the virtual environment active, run:

    pip install lief


# Step 5: Save and Prepare the Script

You’ll need the setuuid.py script file.

### Create the Script:

Open Terminal and create the file:

    nano setuuid.py


Paste the following code:

    import argparse
    import lief
    import uuid


    parser = argparse.ArgumentParser(
        description="Regenerate the uuid of mach-o executables."
    )

    parser.add_argument(
       "path",  
       type=str,     
       help="Path to the executable file to process"
    )

    args = parser.parse_args()

    binaries = lief.MachO.parse(args.path)
    
    new_uuid = uuid.uuid4()

    for idx, mach_o in enumerate(binaries):
        arch = mach_o.header.cpu_type.name

        old_uuid = uuid.UUID(bytes=bytes(mach_o.uuid.uuid))
       
        print(f"Architecture {idx} ({arch}) : old UUID = {old_uuid} new UUID = {new_uuid}")

        mach_o.uuid.uuid = list(new_uuid.bytes)

        binaries.write(args.path)


Save and exit: Press Ctrl+O, Enter, then Ctrl+X.

Make it Executable (Optional):
Run:

    chmod +x setuuid.py


# Step 6: Locate Your 4D Client Executable

The script needs the path to your 4D Client application’s executable.

Find the Executable:

Open Finder, locate your 4D Client .app bundle (e.g., My4DClient.app).

Right-click > Show Package Contents, navigate to Contents/MacOS/.

Note the full path (e.g., /Users/yourusername/Projects/My4DClient.app/Contents/MacOS/My4DClient).
Your project folder could be named anything (e.g., Application, 4D Merged client application, standalone ).

Ensure Write Permissions:
If the file is read-only, copy it to a writable location:

    cp "/path/to/your/app/Contents/MacOS/My4DClient" ~/My4DClient

# Run the Script:
Replace the path with your executable’s location:

    python setuuid.py "/Users/yourusername/Projects/My4DClient.app/Contents/MacOS/My4DClient"

or:


    ./setuuid.py "/Users/yourusername/Projects/My4DClient.app/Contents/MacOS/My4DClient"

Expected Output:
You’ll see something like:

    Architecture 0 (X86_64) : old UUID = old-uuid-here new UUID = new-uuid-here
    Architecture 1 (ARM64) : old UUID = old-uuid-here new UUID = new-uuid-here

This confirms the UUID was updated for each architecture in your universal binary.
if the UUID of  merged 4D client/standlone app was changed after build you should re-codesign the built app afterwards .

# Troubleshooting

* “command not found: brew”: Homebrew isn’t in your PATH. Run eval "$(/opt/homebrew/bin/brew shellenv)" and add it to ~/.zshrc.
* “No module named lief”: Ensure the virtual environment is active and lief is installed.
* “Permission denied”: Copy the executable to a writable folder (e.g., ~/) or use chmod u+w on the file.
* “Not a valid Mach-O file”: Double-check the path points to the executable inside the .app bundle.

# Support
If you encounter issues, contact me with:

* The exact error message.
* The output of python3 --version and brew --version.








