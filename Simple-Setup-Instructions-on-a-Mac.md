# Installing Riffroom on a Mac

Riffroom runs locally on your Mac and lets you separate a song into guitar, vocals, drums, bass, etc.

You only have to do most of this setup **once**.

## 1. Make sure your Mac is compatible

Click ** Apple menu → About This Mac**.

Look for the **Chip**.

It should say something like:

- Apple M1
- Apple M2
- Apple M3
- Apple M4
- Apple M5

Riffroom currently requires an **Apple Silicon Mac**. It will not work on an older Intel Mac.

You should also have **macOS 14 or newer**. 16 GB of memory is recommended.

---

## 2. Open Terminal

Press:

**Command + Space**

Type:

**Terminal**

and press **Return**.

You'll paste the commands below into the Terminal window one at a time.

---

## 3. Install Apple's command-line tools

Copy and paste this into Terminal:

```bash
xcode-select --install
```

Press **Return**.

A window may appear asking you to install Apple's Command Line Tools. Click **Install** and let it finish.

If it tells you they are already installed, that's fine — continue to the next step.

---

## 4. Install Homebrew

Homebrew is a program that makes installing the other pieces Riffroom needs much easier.

Copy and paste this entire line into Terminal:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Press **Return** and follow the prompts.

It may ask for your Mac login password.

**Important:** when Terminal asks for your password, nothing appears on the screen while you type — not even dots or asterisks. That's normal. Type the password and press **Return**.

When Homebrew finishes, run these two commands:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
```

and then:

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

---

## 5. Install the programs Riffroom needs

Copy and paste:

```bash
brew install node ffmpeg
```

Press **Return** and let it finish.

Then install Miniforge/Conda:

```bash
brew install --cask miniforge
```

Press **Return** and let that finish.

You **do not need to install Python separately**. Riffroom will automatically create its own Python 3.11 installation later.

---

## 6. Download Riffroom

In Terminal, run:

```bash
cd ~/Documents
```

Then:

```bash
git clone https://github.com/transistor1/riffroom.git
```

Then enter the Riffroom folder:

```bash
cd riffroom
```

---

## 7. Install Riffroom

Run:

```bash
./scripts/setup.sh
```

This is the main installation step.

You'll see quite a lot of text scrolling by while it installs Python packages, the web interface, and other components.

When it finishes successfully, you should see:

```text
Riffroom is ready. Double-click Riffroom.command or run ./start.sh.
```

---

# Using Riffroom after installation

You don't have to repeat all of the installation steps again.

Open **Finder → Documents → riffroom**.

Inside that folder, find:

**Riffroom.command**

Double-click it.

A Terminal window will open and Riffroom should open in your web browser.

**Leave that Terminal window open while you're using Riffroom.**

Closing it stops Riffroom.

To stop Riffroom manually, click the Terminal window and press:

**Control + C**

---

# The first time you separate a song

Choose a song in Riffroom and select one of the separation models.

The first time you use a particular model, Riffroom has to download the AI model files from the internet.

After they're downloaded, they're stored on your Mac, and the actual song separation runs locally on the Mac rather than uploading your music to a cloud service.

The first separation may therefore take longer than later ones.

---

# If double-clicking Riffroom.command doesn't work

Open Terminal and run:

```bash
cd ~/Documents/riffroom
./start.sh
```

Then open this address in Safari or Chrome:

```text
http://127.0.0.1:8765
```
