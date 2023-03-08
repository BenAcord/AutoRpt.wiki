The steps outlined on this page will walk through the installation process for AutoRpt.

1. Create a home for AutoRpt:
```Bash
cd /opt
sudo mkdir AutoRpt
```

2. Set your user and group as owner.
```Bash
sudo chown kali:kali AutoRpt
```

3. Clone the GitHub repo.
```Bash
git clone https://github.com/BenAcord/AutoRpt.git
```

4. Change directory to the newly hydrated directory.
```Bash
cd AutoRpt
```

5. Review the setup script.
```Bash
more setup.sh
```

6. If you are content with script, run it to install dependencies and create symlinks.
```Bash
./setup.sh
```
7. If setup completed successfully you should be able to view the help using the symlink.
```Bash
autorpt help
```

🥇 Congratulations!  You're ready to use AutoRpt.