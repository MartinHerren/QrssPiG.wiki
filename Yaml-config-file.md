QrssPiG is configured through a config file in Yaml format.
It can partially be configured through command line arguments, but that will either be removed or improved to be able to override some settings from the config file.

The config file has 4 main sections: input, processing, output, upload which are specified below.

# Input section
The input section specifies the data format and information of the input signal. There is only one input configuration.
Currently, there is only one 'type' of input supported: stdin. As it is default the type doesn't need to be specified.

# Processing section
The processing section specifies parameters for the data processing and transformations applied to the data. There is only one processing configuration.

# Output section
The output section specifies parameters for the generated image. Currently, there is only one image generated. In the future, it is planned to be able to generate several or even to support other type of outputs, like a WebSocket stream.

# Upload section
The upload section specifies parameters where to store or upload the generated images. It can either contain a single configuration, or multiple configurations.
There is a mandatory 'type' parameter for every configuration. The remaining, mandatory or optional parameters depend on the type. An optional 'verbose' parameter is honored by most type.

Single configuration:

    upload:
      type: uploadtype
      verbose: false
      params: uploadparams

Multiple configuration:

    upload:
      - type: uploader1type
        verbose: true
        param1: uploader1param1
      - type: uploader2type
        verbose: no
        param1: uploader2param1

## Local upload
Local uploader just saves the image on the local filesystem.
And optional 'dir' parameter can specify a directory. Otherwise, the current working dir is used.

      type: local
      dir: /path/to/dir

## SCP upload
SCP uploader pushes the images over scp to a remote host. Currently only certificate based authentication without passphrase is supported.
All parameter are optional.
'host' specifies the IP or hostname of the server, default value is 'localhost'.
'port' is the ssh port, default to 22.
'user' is the ssh user, defaulting to current user
'dir' is the remote directory, defaulting to home directory

      type: scp
      host: sshserver.net
      port: 22
      user: qrssuser
      dir: /srv/www/qrss

## FTP upload
FTP uploader pushes the image over ftp to a remote host. Plain ftp as well as secure ftps are supported.
The 'type' for ftp is 'ftp'. 'ftps' is supported as a shortcut for implicit ssl on port 990.
All parameter are optional but in practice 'host', 'user' and 'password' have to be set.
'host' specifies the IP or hostname of the server, default value is 'localhost'.
'port' is the ssh port, default to 21 (unless implicit ftps selected, in which case default to port 990)
'user' is the ssh user, defaulting to empty
'password' the user's password on the host to empty
'dir' is the remote directory, defaulting to home directory
'ssl' to configure secure ftp. Valid values: none (default), implicit or explicit. Implicit changes the default port to 990. Explicit ftps is the most common.
'insecure' to allow self-signed ssl certs. Default to 'no'. Doesn't allow certs with wrong domain.

A simple config:

      type: ftp
      host: ftpserver.net
      user: qrssuser
      dir: www/img/

A simple config using secure ftp (explicit mode) accepting self-signed certs:

      type: ftp
      host: ftpserver.net
      user: qrssuser
      dir: www/img/
      ssl: explicit
      insecure: yes