# Edits from the Master Branch:


## Install SCRIPT

Add below just before **Download, check and unpack source**

`#=================================================`
`# Install RUST`
`#=================================================`
`ynh_script_progression --message="Installing RUST..." --weight=1`

`# Set HOME variable`
`export HOME=/root`

`# Install Rust`
`curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y`

`# Add Rust to PATH and reload PATH`
`echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> $HOME/.bashrc`
`source $HOME/.bashrc`


Added below code after Python environment created and pip, setuptools and wheel installed. Will install the two tricky libraries first

`ynh_exec_as $app $install_dir/venv/bin/pip3 install cryptography==42.0.4 scikit-learn==1.4.0`

