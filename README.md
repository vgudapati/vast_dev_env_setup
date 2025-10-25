# README

0. Configure global git user.name and user.email 
1. Search for the instance that you need
    ```
    vastai search offers "inet_down > 6000 gpu_ram > 75 gpu_ram < 100 gpu_name=A100_SXM4"
    ```
2. Create an instance
    ```
    vastai create instance 26307877 --image pytorch/pytorch --disk 512
    ```
3. Find the host name and port number from the connect button for the instance, which will look like this.

    ```
    ssh -p 16730 root@ssh6.vast.ai -L 8080:localhost:8080
    ```

4. Create a ssh config entry in ~/.ssh/config file as below
    ```
    Host vast-instance
    HostName ssh6.vast.ai
    Port 16730
    User root
    IdentityFile "<user_dir>\.ssh\<private_ssh_key>"
    ```
5. Configure global git user.name and user.email 
    ```
    git config --global user.name "<username>"
    git config --global user.email "<email>"

    ```