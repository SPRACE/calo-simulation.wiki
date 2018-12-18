## Instructions for using TF on the DEVPHI server.

## login the DEVPHI server

```
$ ssh -X your_ldap_user@devphi.ncc.unesp.br
```

## Accessing/sharing your files

To access your files inside the container, they just need to be inside the directory `/data` of any server in the manycore cluster.


## Export environment variables:

Add the following snippet to your bash config file ( `~/.bashrc` ): 

```
#Path_var
export PATH="$PATH:/usr/local/cuda/bin"
export PATH="$PATH:/usr/local/cuda/lib64"
export PATH="$PATH:/opt/anaconda3/bin"
export PATH="$PATH:$HOME/bin"

#LD_LIBRARY_PATH_var
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/usr/local/cuda/lib64"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/usr/local/cuda/extras/CUPTI/lib64"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/usr/lib/x86_64-linux-gnu"
```

After that:

```
source ~/.bashrc
```

## Creating CONDA ENV:

```
$ conda create -n your_container_name
```

## RUN your container:

```
$ source activate your_container_name
```

## Installing optimized version of tensorflow inside your container:

```
$ pip install --upgrade pip --user
$ pip install /opt/tools/tensorflow_pkg/tensorflow-1.11.0-cp36-cp36m-linux_x86_64.whl --user
```

## Installing applications inside your container:

```
$ conda install application_name
```

Second option: 

```
$ pip install application_name
```

E.g.

```
$ conda install keras

$ conda install jupyter notebook
```

The jupyter will show the session token.

After that, you can access the notebook using the browser: 

`http://devphi.ncc.unesp.br:8888/?token=your_session_token_here`


## To exit the container:

```
$ source deactivate
```