1. `mkdir MIDAS; cd MIDAS`
2. Clone MIDAS from Github `git clone https://github.com/marinerhemant/MIDAS`
3. cd to FF (`cd MIDAS/FF_HEDM`)
4. Now make MIDAS FF code: `make orthros`
5. An error may show about unavailability of `m4` software. In that case, install `m4` as root: `su; apt-get-install m4`.
6. From `/home/software-dev/MIDAS_dev/MIDAS/FF_HEDM/` copy `sites32.xml` file to `./local`. Edit the `sites32.xml` to replace all occurrences of `software-dev` with your username.
7. All MIDAS commands should be available in `~/.MIDAS/` now.