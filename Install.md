### Install

```
$ sudo apt install python3 make git wget
```
```
$ git clone -o gh https://github.com/ponyatov/CPDS ~/CPDS
$ cd ~/CPDS
```
```
~/CPDS:$ python -m venv .
~/CPDS:$ . bin/activate
```
```
$ make install
```
```make
install: js
	# python3 -m venv .
	# . bin/activate
	pip install -U pip
	pip install -r requirements.txt
	$(MAKE) requirements.txt
```