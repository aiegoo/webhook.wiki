# Overview [link](https://github.com/tonyrhee/ansible/wiki/automating-git-events-with-webhook----gitLab-version)
>(프로세스)

Here, we need to configure two things - 
1. A python server on the client (system which will have the clone of the repository, assuming it is at the IP 54.180.86.51) with a bash script to do 'git pull' (슬레이브 구성: 깃풀 트리거 방생시 실행 되는 파일)
2. A webhook on gitlab to tell the python server created in the previous step that it is now time to pull (마스터 또는 해당 리포에서 트리거 발생 시킴 -- 푸쉬 또는 태크 지정)

# Step 1
Download git_hook.py and git_pull.sh on your client system.

Place the files in a folder called 'python_pull' inside /root/repos folder
설정 방법 - 
1. change the path of the `subprocess.call` function if necessary (파일 경로 확인 후 변경 요함)
Currently, the value here is
``` subprocess.call(["/root/repos/python_pull/git_pull.sh", repo_name]) ```
# Step 2
Clone your target repository on the client system (리포 클론 실행)

(예)

```git clone http://root:1JBH2XWxv9Btx4RbbnF1@206.189.40.80/root/gitlabpw.git```

(이토큰은 관리자/소유자 계정에서만 생성 가능합니다)

❗️ 스크립트 경로와 실제 클론한 경로가 상이한 경우 웹후크는 정상 작동 된것으로 보이지만 업데이트는 발생하지 않습니다.

# Step 3 
>(웹후크 설정) 
>실무에서는 토큰 생성, 패스 지정, 웹후크 설정 모든 한번에 하고 한줄 명령문과 스텝1의 파일과 경로 설명 정도의 안내문을 클라이언트에 발송)

Set up the webhook by following the steps in the image below 
![Add Gitlab Webhook](https://user-images.githubusercontent.com/56853822/70198756-14fbeb80-1753-11ea-81e9-0a04bba6a838.png)

## codes 
> git_pull.sh

```
#! /bin/bash
git fetch --all
git checkout --force "origin/master"

```

> git_hook.py

```
from flask import Flask, request
import json
import hmac
import os
import subprocess
import hashlib
app = Flask(__name__)

SECRECT_KEY = os.getenv('WEBHOOK_SECRET_KEY')

def validate_signature(data):
  sha_name, signature = request.headers['X-Hub-Signature'].split('=')
  if sha_name ! = 'sha1':
    return Flase

   mac = hmac.new(str(SECRET_KEY), msg=str(data), digestmod=hashlib.sha1)
   return hmac.compare_deigest(mac.hexdigest(), str(signature))

@app.route('/payload', methods=['POST'])
def foo():
  data = json.loads(request.data)
  flag = validate_signature(request.data)
  subprocess.call("git_pull.sh)
  return "OK"

if __name__ == '__main__':
  app.run(host='0.0.0.0', port=8000)

```
