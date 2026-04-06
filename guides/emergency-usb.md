# Pendrive

This guide describres how to setup a EDC pendrive with the following features:

- Bootable (OS through Ventoy)
- EDC data
  - public
  - private
  - encrypted

# Prepare

Requirements:
- Pendrive (no data)
- [Ventoy](https://www.ventoy.net/en/download.html)
- Some operating system isos

1. Format the pendrive to **fat32**
2. Install [Ventoy](https://www.ventoy.net/en/doc_news.html).
2.1. Run **VentoyGUI.x86_64**
2.2. Select the target pendrive
2.3. Go to options and ensure the **Secure boot support** and **Partition style: GPT** are checked
2.4. Optionally consider to create a partition for separate the OS and data if you know the sizes you will need, else both will use the same partition.
2.4. Click on the **Install** button
3. Copy the OS iso files to the **Ventoy** partition. The **VTOYEFI** partition has the Ventoy data, **DON'T TOUCH THIS**.

## Add persistence

Reference: https://www.ventoy.net/en/plugin_persistence.html

1. Create a file called **ventoy.json** in the **ventoy** directory of the **Ventoy** partition that defines the persistence files for the OS images. For example:
```
{
    "persistence":[
        {
            "image": "/kali-linux-2025.3-live-amd64.iso",
            "backend":[
                "/persistence/persistence_ext4_1GB_persistence.dat"
            ]
        }
    ]
}
```

2. Create the **persistence** directory in the **Ventoy** partition:
```
mkdir persistence
```

Store the persistence files on this directoy and ensure the **ventoy.json** points to this path.

# EDC Data

## Public

This is the data that is not protected.

## Private

Data protected with a password in a zip or 7z file.

1. Create a zip file with password:
```console
zip -er protected.zip myfolder/

```

## Encrypted

Store data in a veracrypt container.

1. Create a veracrypt container

```console
dd if=/dev/zero of=secure.vc bs=1M count=200
```

> Create a file called **secure.vc** with 200MB


On Linux, mount the container:
```console
veracrypt --text \
  --create secure.vc \
  --size 200M \
  --volume-type normal \
  --encryption AES \
  --hash SHA-512 \
  --filesystem FAT \
  --password "YOUR_PASSWORD_HERE" \
  --pim 0 \
  --keyfiles "" \
  --random-source /dev/urandom

```

> Replace the password

2. Access to the data:

```console
sudo mkdir /mnt/secure
veracrypt --text --mount secure.vc /mnt/secure --password "YOUR_PASSWORD_HERE"
```

3. Dismount

```console
veracrypt --text --dismount ~/mnt_vc
```

On Android:

- [EDS LIte](https://play.google.com/store/apps/details?id=com.sovworks.edslite&hl=es_419)

# Access secure data

## Linux

Requirements:
- veracrypt

1. Access to the data:

```console
sudo mkdir /mnt/secure
veracrypt --text --mount secure.vc /mnt/secure --password "YOUR_PASSWORD_HERE"
```

The data will be accessible through `/mtn/secure` directory.

2. Dismount

```console
veracrypt --text --dismount /mnt/secure
```

## Android

- [EDS LIte](https://play.google.com/store/apps/details?id=com.sovworks.edslite&hl=es_419)

# Access to protected data

## Linux

Requirements:
- zip

1. Decompress file
```console
unzip protected.zip -d protected
```

> This decompress the `protected.zip` file into the `protected` directory.

You will be prompted for the password.
