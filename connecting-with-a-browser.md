## Connecting to the jupyter server running in a container from a browser 

You can connect to the jupyter server from your host OS by browsing to [localhost:8888](localhost:8888).  You will need to enter the token displayed in the terminal when you started the container.

It will be in a line that looks like this
`http://127.0.0.1:8888/tree?token=c9f817e64deb48b776ae74e6df6caede88a1a6e714448a23`

Copy the token, then paste it into the jupyter server login page, and click `Log in`.

## Creating a test notebook

You can create a test notebook in the container by clicking the `New` button in the top right corner of the jupyter server page and selecting `Python 3`.  This will create a new notebook in the `/workspace` directory in the container.  You can then test that you can connect to cogent3 and quesy it's version using the commands below:

```python
import cogent3
cogent3.__version__
```

![Jupyter Notebook from the browser](https://github.com/cogent3/Cogent3Workshop/assets/1835007/80178242-bf13-475e-b699-b312d7807a3c)