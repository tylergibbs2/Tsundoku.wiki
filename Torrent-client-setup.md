Tsundoku supports a multitude of torrent clients. Please view the setup instructions below if you are having trouble getting started.

I personally recommend that, whichever torrent client you choose, you set it up as a Docker container. It's easier to setup and manage. When inputting the host location for a torrent client in a Docker container, you can simply input the container name for the host. Otherwise the host will likely be `localhost`.

These setup guides are for newer users. Users with a more advanced configuration setup are likely to be able to complete installation without these guides. If you need further assistance, please feel free to ask for help on the [Discord](https://discord.gg/thxN858gXm).

All the configuration shown below in Tsundoku can be found under `Config > Torrent Client`.

Already finished setting up your download client? Check out [[The First Show]].

## Contents

- [Deluge](#Deluge)
- [qBittorrent](#qBittorrent)
- [Transmission](#Transmission)

## Deluge

### Configuration in Deluge

Setup for Deluge requires a 3rd party plugin to enable the API so Tsundoku can interact with it.
The steps for installing that plugin can be [found here](https://github.com/idlesign/deluge-webapi#installation).

The WebAPI and the WebUi plugins are both required for Tsundoku to connect with Deluge. The default port is set to `8112` and the default password is `deluge`. There is no username involved in this process. Password changes require a restart of Deluge to take effect.

![deluge-configuration](https://user-images.githubusercontent.com/1884865/206813370-ace3d9ce-9efa-4f22-a180-580a2fd08c58.png)

### Configuration for Deluge in Tsundoku

![deluge-tsundoku-configuration](https://user-images.githubusercontent.com/1884865/206813213-15aa3594-5d9e-458b-b9df-1975d5904510.png)


## qBittorrent

### Configuration in qBittorrent

![qbittorrent-configuration](https://user-images.githubusercontent.com/1884865/206813676-96181c6b-4ef4-4598-9cae-186679f5f15f.png)

### Configuration for qBittorrent in Tsundoku

*NOTE:* The client host is listed as `qbittorrent` in this screenshot because in this image I have qBittorrent installed as a Docker container, and that container's name is `qbittorrent`.

![qbittorrent-tsundoku-configuration](https://user-images.githubusercontent.com/1884865/206765852-56a7966d-e217-4390-a727-55e8a1eb8801.png)


## Transmission

*I've only tested with version 3.x.x.*

### Configuration in Transmission

By default it looks like the password field is filled out, but there is no password set. I recommend clearing that field and entering your own secure password.

![transmission-configuration](https://user-images.githubusercontent.com/1884865/206814027-371c4912-8a27-4c1a-9151-88bfbdf8077d.png)

### Configuration for Transmission in Tsundoku

![transmission-tsundoku-configuration](https://user-images.githubusercontent.com/1884865/206813783-15a71fe7-5ded-4b5b-af88-614dd72e03ea.png)
