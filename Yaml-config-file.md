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