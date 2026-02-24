# LinuxServers-Exercise18Apache2

## 1. Installing apache.

To install apache we simply type `$sudo apt install apache2 -y`

This will install apache. we still need to start it

To start apache we can use the `$sudo service apache2 start`

But this requires us to reload the daemon first.

<img width="1448" height="172" alt="image" src="https://github.com/user-attachments/assets/29737716-ee2d-4d77-ad98-7909faddb5d9" />

As we can see the apache daemon is running.

<img width="1896" height="359" alt="image" src="https://github.com/user-attachments/assets/5d62e67e-8e61-418a-b485-a1fc82c56cd7" />

In this exercise we are also intended to remove apache2, but i will avoid this as my internet was being flakey and wouldn't install apache earlier and i do not wish to take the risk of uninstalling it.

## 2. apache folders.

Here are is the contents of the apache2 directory.

<img width="654" height="365" alt="image" src="https://github.com/user-attachments/assets/9b39a10a-f45c-4e0b-9290-1fc8fc0d5b16" />

apache2.conf is our config file aka settings.

ports.conf is the config file for the ports.

in conf-availible we have the global configs to the entire webserver.

mods-enabled is the same but for modules.

sites-enabled are all the web pages that are hosted on the apache2 client.

## 3. creating a www page.

to create a www page we need to make the webpage to test that it exists.

First we make an index.html file with the code `$sudo mkdir /var/www/html` and `$sudo nano /var/www/html/index.html`.

then we insert some basic HTML for testing.

## 4. enable userdir_module

We simply run the command to enable apache2 userdir `$sudo a2enmod userdir` to disable change enmod to dismod

## 5. restart apache2 daemon
Apache tells us we need to restart the sercvice daemon, i forgot sudo but it still works.

<img width="694" height="253" alt="image" src="https://github.com/user-attachments/assets/eb2ea52d-ddf5-4aed-a38c-2bf8848896f7" />

## 6. Create public_html in home

we create a direcotory using mkdir called public_html and then nano in a index.html

In here we write some test html code.

## 7. Testing.

We can curl to the server to see if it exists.

To find the server ip use `$apache2ctl -S` and look for "VirtualHost configurations"

<img width="420" height="230" alt="image" src="https://github.com/user-attachments/assets/301609cc-3bea-446e-99cb-c723f5e1d9b7" />

## 8. Passwords

Lets make a password.

To make a password we need to create a htpasswd file.

`$sudo htpasswd -c /etc/apache2/.htpasswd toast` will create a password file for the user toast. It will also automatically prompt you for the password.

<img width="541" height="106" alt="image" src="https://github.com/user-attachments/assets/7f3b1e6a-8996-4e95-a3b7-71449f0e9376" />

Next we need to create a htaccess file in the public_html folder.

<img width="330" height="59" alt="image" src="https://github.com/user-attachments/assets/fea17dc7-c24a-4b0e-bb3a-9b9ecb888ecb" />

In this file we need to make the user require authentication form the password file so we type the code in the image in to the file.

<img width="400" height="111" alt="image" src="https://github.com/user-attachments/assets/c5d921e8-9733-4036-8c91-487c100b9acd" />

Here we have the password working

<img width="733" height="636" alt="image" src="https://github.com/user-attachments/assets/3de91b71-230f-4805-a0b1-4b693a02fc38" />

## 9. Protection for /var/www/html

For the global directory it is better to put the password directly in to apache.

use `$sudo nano /etc/apache2/sites-availible/000-default.conf`

Remember to mark who edited and when.

<img width="595" height="183" alt="image" src="https://github.com/user-attachments/assets/f59b9b3c-209a-4aae-8f74-8d0f33ca87f6" />

Lets test it!

it Works!

<img width="459" height="97" alt="image" src="https://github.com/user-attachments/assets/dcd6fe22-74d3-4220-927a-010830feb0b2" />
