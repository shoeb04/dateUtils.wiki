$ ssh-keygen.exe
Generating public/private rsa key pair.
Enter file in which to save the key (/c/Users/Administrator/.ssh/id_rsa):
Created directory '/c/Users/Administrator/.ssh'.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /c/Users/Administrator/.ssh/id_rsa.
Your public key has been saved in /c/Users/Administrator/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:cvDbQdrCAOmIttTK7K+jefJGhvxj2lkLy1OaP1rvS9o Administrator@LAB2-7
The key's randomart image is:
+---[RSA 3072]----+
|    ..           |
|    ..           |
| ..o  o   .      |
|.o...  = +       |
|*.o   . S o      |
|.*o  . o + .     |
|.o..+o .. .      |
|.+=B*.*          |
|+BBB=+oE.        |
+----[SHA256]-----+

Administrator@LAB2-7 MINGW64 ~/dateUtils (UpdateGroupID)
$ cat at c/users/
cat: at: No such file or directory
cat: c/users/: No such file or directory

Administrator@LAB2-7 MINGW64 ~/dateUtils (UpdateGroupID)
$ cat /c/Users/Administrator/.ssh/id_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDVRC8igr3LDqra/UuzmLO63gIye1fc2jzE6SrSle6Dslmq5zqU7XwTefQfQcy4w43wUmzVJmu/CmSznsZZhCjC5HvbAh7MB0Q0q2JbeSsrT6wd5BdWHZgt6yqv+WmH10tttwgsl5uvfLYPWuccXab1XDPjdOIjzc79pL9oPmSYXvUVIIQzXXwBTy/KyEy5nCIDkkokmkWYbyWHi5OFyZ168MncLZq1+t5mIu/64B/QvHQdEL9Y9fLfeadNJGIyu597U883FKa9wPGFH8/4Qiyb5sL0t3sco5PNWwBUEjcSZTC0V+CS4rvVlf1Sp65lj8P5eAL46oJvmSHOhfh2PXZ3Cj7lSY7Oja5ypBVtoJrBhnqTYxZpo0D/39w/+GnKbHfl7WzjdBVsQlSllv9YEtRk5On4vEJfuemTryVQqmYwB2/vJP5epbtVnwaV3rLKtH34aLdI5SJnGRsekLvXRXZKhh+MMFxzQXbk+oghmn3wWy3KaR+v/2iVyio+wEsNRK8= Administrator@LAB2-7

Administrator@LAB2-7 MINGW64 ~/dateUtils (UpdateGroupID)
$ git remote -v
origin  https://github.com/shoeb04/dateUtils (fetch)
origin  https://github.com/shoeb04/dateUtils (push)

Administrator@LAB2-7 MINGW64 ~/dateUtils (UpdateGroupID)
$ git remote add sshurl git@github.com:shoeb04/dateUtils.git

Administrator@LAB2-7 MINGW64 ~/dateUtils (UpdateGroupID)
$ git remote -v
origin  https://github.com/shoeb04/dateUtils (fetch)
origin  https://github.com/shoeb04/dateUtils (push)
sshurl  git@github.com:shoeb04/dateUtils.git (fetch)
sshurl  git@github.com:shoeb04/dateUtils.git (push)
