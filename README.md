# packer
packer plugins install github.com/hashicorp/amazon
packer.exe validate --var-file packer-vars.json packer.json
packer.exe inspect --var-file packer-vars.json packer.json
packer.exe build --var-file packer-vars.json packer.json
