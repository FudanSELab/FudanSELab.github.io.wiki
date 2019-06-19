## 说明
这是我们实验室研究工作的汇总，方便统一管理和展示，包括我们发表的论文，发布的工具，公开的数据，论文的replication package等。


## 修改教程和规范
### 添加录用论文
1. 修改[README.md](https://github.com/FudanSELab/FudanSELab.github.io/blob/master/README.md), 在上面添加论文的标题，作者列表，会议名和缩写。
### replication package迁移
如果论文有对应的发布包，在审稿阶段应该是一个匿名的链接，而正式录用后就需要到github 的FudanSELab这个组织下，方便统一管理。以下是迁移教程，推荐使用第一种。迁移过后，如果链接发生改变，论文的最终定稿版本使用最新的链接。
#### 1. 整体迁移
具体参加github 的github pages的教程，github支持为每个项目创建一个可以访问的页面，这个页面的内容是可以根据项目的README自动渲染的，具体的可以参见一些教程，如[教程1](https://sspai.com/post/54608),[教程2](http://wiki.jikexueyuan.com/project/github-pages-basics/user-org-pro-page.html),[教程3](https://pages.github.com/)
1. 创建一个新的项目作为replication package的项目，项目名是"Research"+会议名+年份+论文缩写。
2. 去项目的setting选项开启github pages，那么就能通过一个链接访问这个项目README渲染出来的网页。
3. 修改replication package项目README.md添加的内容，可以直接将之前的发布包的内容复制进这个项目，包括一些数据文件，然后在README.md中可以使用一个链接来指向在这个github仓库中的文件。
4. 如果数据文件太大(>100M)，不适合直接托管到github项目，可以采用放到google硬盘的方式，然后在README.md页面上添加一个链接到google 硬盘的链接。
5. 修改完整后，修改[FudanSELab入口项目的README.md](https://github.com/FudanSELab/FudanSELab.github.io/blob/master/README.md)，在对应论文的地方添加新的replication package的新的地址（基于fudanSELab这个组织的地址）。


#### 2. 链接挂载
replication package的内容难以迁移，比如有些时候replication package包含了一些特别大的文件，或者不方便迁移，可以选择直接修改[README.md](https://github.com/FudanSELab/FudanSELab.github.io/blob/master/README.md)，在对应论文下面添加一个外部链接，指向原来的replication package的网址。 但是不推荐，能迁移还是进行迁移。



