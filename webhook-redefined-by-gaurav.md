sumamry
## 설치 요건
> pip3 install gitpython

`git-run.py`
> 설계는 리모트의 상태를 5분마다 체크하여 tag의 변화가 있을 때 깃풀 명령을 실행 함. 
> 파일의 위치는 대상 리포외의 장소에 저장하고 다음 명령을 실행
`nohup python3 git-run.py &`

> 서비스 형태로 등록하여 서버 재시작후에도 가동 되도록 하는 것은 미제입니다.

## 변경 가능한 부분

> 리포 패스 정의
` repo = git.Repo('path/to/repo')`

> 상태 변화 체크 하는 시간 설정
`time.sleep(60*5)`



```python
#!/usr/bin/python
import git
from git.refs.tag import TagReference
import os
# from sendemail import send_email
import time

while True:
    repo = git.Repo(os.getcwd())
    remote = repo.remotes.origin
    remote.fetch()
    print(repo.head.commit == remote.refs.master.commit)
    if repo.head.commit != remote.refs.master.commit:
        tagref = ''
        if TagReference.list_items(repo):
            tagref = TagReference.list_items(repo)[-1]
            print(tagref.tag.message)
        remote.pull()
        with open('status.txt', 'a+') as f:
            f.write(f'{repo.head.commit.authored_datetime} {remote.refs.master.commit} {repo.head.commit.message} {tagref.tag.message}\n')
            print('pulled')
            f.close()
    else:
        print('Not pulled')
    print(repo.head.commit == remote.refs.master.commit)
    # print(remote.refs.master.commit)
    # print(repo.head.commit)
    # print(repo.head.commit.message)
    time.sleep(60*5)
```

[repo link](https://github.com/aiegoo/webhook/tree/git-pull/python_pull)
# Overview
Here, we need to configure two things (for each clone on slaves) - 
1. A python server on the client (system which will have the clone of the repository, assuming it is at the IP 54.180.86.51) with a bash script to do 'git pull'
2. A webhook on gitlab to tell the python server created in the previous step that it is now time to pull

# Step 1
Download git_hook.py and git_pull.sh on your client system.

Place the files in a folder called 'python_pull' inside /root/repos folder - this path can be changed if required. If not required, move on to Step 2.
Instructions on changing it are as follows - 
1. In git_hook.py, Line 26 - change the path of the `subprocess.call` function
Currently, the value here is
``` subprocess.call(["/root/repos/python_pull/git_pull.sh", repo_name]) ```
Here, `"/root/repos/python_pull/git_pull.sh"` denotes the path of the git_pull.sh file. If you have placed this file at some other location, then you can mention that path here.

# Step 2
Clone your target repository on the client system

Assuming your target repository is `http://206.189.40.80/root/gitlabpw`, clone it using access token as follows -
```git clone http://root:1JBH2XWxv9Btx4RbbnF1@206.189.40.80/root/gitlabpw.git```

You can create this token at http://206.189.40.80/profile/personal_access_tokens

You have to clone it in the folder /root/repos - this path can be changed if required. If not required, move on to the next step.
Instructions on changing it are as follows -
1. In git_pull.sh, Line 3 - change the path of the `cd` command
```cd /root/repos/$1 && git fetch --all && git checkout --force "origin/master"```

Here `cd /root/repos/$1` denotes the path where `git_pull.sh` expects the cloned repository to be present in a folder denoted by `$1` which is explained in the next step.
![image](https://user-images.githubusercontent.com/42961200/120156471-f7ff8600-c22c-11eb-935e-1252f5044fab.png)
# Step 3
Set up the webhook by following the steps in the image below

![Add Gitlab Webhook](https://user-images.githubusercontent.com/56853822/70198756-14fbeb80-1753-11ea-81e9-0a04bba6a838.png)

In this image, the value after `payload`, in this case `gitlabpw` i.e. the name of the repository, becomes $1 in git_pull.sh of the previous step.
Make sure the target URL and port is correct.

# Step 4
1. Make sure git_pull.sh is executable

```chmod +x git_pull.sh ```

2. Make sure you have installed flask

```pip install flask ```

3. Run the python app

```python git_hook.py``` 
You can also run it using nohup so that it runs in the background -
```nohup python git_hook.py &```
