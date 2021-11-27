```
$ mkdir temp1
$ cd temp1
$ git clone https://github.com/aki27kbd/qmk_firmware.git
$ cd qmk_firmware
$ git remote add sekigon https://github.com/sekigon-gonnoc/qmk_firmware.git
$ git remote -v
■結果
origin  https://github.com/aki27kbd/qmk_firmware.git (fetch)
origin  https://github.com/aki27kbd/qmk_firmware.git (push)
sekigon https://github.com/sekigon-gonnoc/qmk_firmware.git (fetch)
sekigon https://github.com/sekigon-gonnoc/qmk_firmware.git (push)

$ git fetch sekigon
$ git checkout -b dev/ble_micro_pro sekigon/dev/ble_micro_pro
$ git branch -v
■結果
* dev/ble_micro_pro 37b63c5724 v0.11.0
  master            59e1513477 Revert "handwired/split89 Layout Macro Refactor (#15210)" (#15284)

$ git push origin dev/ble_micro_pro
■結果
Total 0 (delta 0), reused 0 (delta 0)
remote: 
remote: Create a pull request for 'dev/ble_micro_pro' on GitHub by visiting:
remote:      https://github.com/aki27kbd/qmk_firmware/pull/new/dev/ble_micro_pro
remote: 
To https://github.com/aki27kbd/qmk_firmware.git
 * [new branch]            dev/ble_micro_pro -> dev/ble_micro_pro

$ cd ../../
$ rm -rf ./temp1
```