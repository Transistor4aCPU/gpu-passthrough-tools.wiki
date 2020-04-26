Install git to clone the GPU passthrough scripts
`sudo apt-get install git`

Clone the GPU passthrough tools
`git clone https://github.com/Transistor4aCPU/gpu-passthrough-tools.git`

Rename and move the folder
`sudo mv gpu-passthrough-tools/ /usr/share/gptools/`

Move the start file
`sudo mv /usr/share/gptools/gptools /usr/bin/gptools`