The following script will install [Jupyter](http://jupyter.org/) and all its useful dependencies via the [jupyter-install.sh](https://gist.github.com/fsquillace/721015d093c7e98faa284bc2d7bed3f8) gist and run a Jupyter Notebook:

```bash
export JUNEST_HOME=~/.junest-jupyter
junest -f pacman --noconfirm -Sy python-pip
curl -s https://git.io/vHTfc | junest -f
junest -f jupyter notebook --no-browser
```