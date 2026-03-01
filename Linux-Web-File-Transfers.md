- - - 
# 1. Apache2

```bash
sudo systemctl start apache2
ls -al /var/www/html
```

These are the default files in the web root. The **index.html** file contains the HTML for the main web page. We can modify, add, and/or remove files in **/var/www/html/** according to our needs.
# 2. Python 3

```bash
python3 -m http.server <port>
```
On another machine
```bash
wget http://<ip address>:<port>/file
```
`wget` will download is.  `curl` will display the contents in your terminal