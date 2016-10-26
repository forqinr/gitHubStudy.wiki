#Base settings

1.Install at Ubuntu
 - `apt install git`

2.Global Setting
  - `git config --global user.name "Firstname Lastname"`
  - `git config --global user.email "your_email@example.com"`
  - `git config --global color.ui auto`

3.Create Private Key
  - `ssh-keygen -t rsa -C "your_email@example.com"`

    then ,press `Enter`,later,put the passphrase twice.
    After,we will find the `The key fingerprint` and `The key's randomart image` .

  - put `cat ~/.ssh/id_rsa.pub` to see the words of passphrase

4.Create Public Key
  - sign in github.com,go to Setting,click "SSH and GPG Keys",then "add new Keys",put in the private key

5.Clone From remote(github)
  - go to github and open the Responsity want you want to clone
  - clone the path(like this:`https://github.com/forqinr/gitHubStudy.wiki.git`)(tips:code and wiki have different url)
  - go to the gitBash,input this command `git clone https://github.com/forqinr/gitHubStudy.wiki.git` (plz change the well path)

6.Get the Last Version From Remote
  - `git pull`

7.Commit changes
  - `git add filename`
  - `git commit filename -m "commit message"`
  - `git push`
