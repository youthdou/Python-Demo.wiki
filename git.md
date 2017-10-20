## 常用命令
`git pull origin master` <br/>
`git push origin master` <br />
`git status` <br />
`git commit -m "log message"` <br />
`git commit -a`
* rename <br />
`git mv old_file_name new_file_name` <br />

* 撤销修改 <br />
`git checkout -- file` <br />

* 从Repository移除文件 <br />
`git rm --cached mylogfile.log` <br />
`git rm --cached -r mydirectory` <br />

## 修改git默认的编辑器nano为vim
`git config --global core.editor vim`