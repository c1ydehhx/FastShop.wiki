FastShop 使用 [Docker](https://www.docker.com/) 來設置專案。



## Docker 安裝

- Windows

  - 你可以安裝 [Docker-Desktop](https://www.docker.com/) 來設置 Docker 環境，接著使用指令來安裝環境。

- Linux

  - 使用 apt-get 來安裝 Docker

    ```
    sudo apt-get install Docker
    ```

    

## Project 環境安裝

使用指令來安裝。

```
docker build -t fastshop
docker run -it fastshop
```