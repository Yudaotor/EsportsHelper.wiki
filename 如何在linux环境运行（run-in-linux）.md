​本文使用的是ubuntu22.04，如果你是其他的linux，思路一致，局部代码自行变通  
和windows一样，来自中国大陆的需要配合VPN使用  
前置准备

1. sudo apt install git -y

2. sudo apt install python3-pip -y

3. sudo apt install pipenv

4. sudo apt install vim -y

   下载并安装谷歌浏览器

5. wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb

6. sudo dpkg -i google-chrome-stable_current_amd64.deb 

   clone 项目

7. git clone https://github.com/Yudaotor/EsportsHelper.git

8. cd EsportsHelper
   安装环境

9. pipenv install -r requirements.txt

   修改配置

10. vim config.yaml

11. 输入i后进入编辑模式，将headless设置为True，platForm设置为"linux"

12. 按一下esc，输入:wq后按回车键,实现保存并退出（注意，这个冒号也要输入）

    运行程序

13. pipenv run python main.py