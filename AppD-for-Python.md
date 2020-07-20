gcp demo uses images wit python 2.7
python 2.7 is deprecated, but we try to make it work.

[Py agent docs](https://docs.appdynamics.com/display/PRO45/Python+Agent)
[See agent compatibity](https://docs.appdynamics.com/display/PRO45/Python+Supported+Environments)

- Add to requirements.in a line ` appdynamics<20.7.0 `
- run ` pip-compile --output-file=requirements.txt requirements.in `
  requirements.txt got a few new packages, including:
  ```
  appdynamics-bindeps-osx-x64==11.0  # via appdynamics
  appdynamics-proxysupport-osx-x64==1.8.0.212.1  # via appdynamics
  appdynamics==20.3.0       # via -r requirements.in
  ```
- pip install -U -r requirements.txt
- create cgf file in the python source folder - pyagent.cfg. For Example
    ```
    [agent]
    app = gcp-demo
    tier = recommendationservice
    node = recommendationservice-1

    [controller]
    host = 192.168.2.100
    port = 8090
    ssl = false
    account = customer1
    accesskey = dcdcbda3-ac89-4115-bf4d-25f4f3ecf4b2
    ```
7. for example run recomendation service:
   ` pyagent run -c pyagent.cfg recommendation_server.py `
or fullpath:
   ` pyagent run -c /Users/kozlova/program/repos/microservices-demo/src/recommendationservice/pyagent.cfg /Users/kozlova/program/repos/microservices-demo/src/recommendationservice/recommendation_server.py `

pyagent run -c /Users/kozlova/program/repos/microservices-demo/src/recommendationservice/pyagent.cfg /Users/kozlova/program/test_pyagent/1.py

**ERROR: get an error on any os and in any py version and both 20.7 and 20.3 pagent versions**
