# 概述

在CI构建完成之后，`develop`分支上会打上包含时间戳和提交记录的标签，表明该提交记录**可能**可以作为版本发布的候选，在进一步测试之后，根据标签信息将相关提交记录合并到`master`分支，再进行后续版本发布。

# Merge Request

GitLab的Merge Request功能操作对象是**分支**而非标签，因此在CI结束之后应创建对应标签的分支，以标签值命名，即时间戳加上提交记录的hash值，并推送到服务器上，这样才能使用Merge Request功能对分支进行合并，注意在最后需要删除源分支，即以标签命名的临时分支。

![remove-source-branch](images/remove-source-branch.png)