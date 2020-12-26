These instructions are for Debian distros.  Your specific commands may differ.

1. Navigate to your desired install directory:
* `cd /path/to/scripts_Directory`
2. Update your package manager with:
* `apt update`
3. Install git, python3 python3 pip and FFMPEG with:
* `apt install git python3 python3-pip ffmpeg -y`
4. Clone this repository with:
* `git clone https://github.com/jsaddiction/TrailerTech.git`
5. Navigate into the new directory:
* `cd /TrailerTech`
6. Install script dependencies with:
* `python3 -m pip install -r requirements.txt`