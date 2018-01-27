QrssPiG is configured through a config file in Yaml format.

The Yaml format is based on **key**: _value_ where a _value_ could also be a list of values or a sub section of multiple **key**: _value_. In this document **keys** are marked in **bold** and _values_ in _italic_.

**In yaml documents the indentation must be done using spaces, not tabs !**

The config file has 4 main sections: **input**, **processing**, **output**, **upload** which are specified below.

# Input section
The **input** section specifies the data format and information of the input signal.

There is only one **input** configuration.

Currently, there is only one **type** of input supported: _stdin_. As it is default the type doesn't need to be specified.

The **input** section starts with the **input** key.

# Processing section
The **processing** section specifies parameters for the data processing and transformations applied to the data.

There is only one **processing** configuration.

The **processing** section starts with the **processing** key.

# Output section
The **output** section specifies parameters for the generated image.

Currently, there is only one image generated.

In the future, it is planned to be able to generate several (with different time ranges for example) or even to support other type of outputs, like a WebSocket stream.

The **output** section starts with the **output** key.

* **orientation**
Orientation of the graph (time axis) _horizontal_ or _vertical_
* **minutesperframe** 
* **secondsperframe**
Size in minutes of seconds per frame. If both are given secondsperframe is taken
* **freqmin**
* **freqmax**
Min and max frequencies to show on image. Must be inside the allowed range by the sample rate. Frequencies can be given in absolute values or relative to the base band. If a given value is valid in the baseband it is taken as relative to the base band. Otherwise it is checked if valid as absolute frequency.
* **dBmin**
* **dBmax**
Min and max dB values to calculate dB to color map.
* **font**
Path to font to use for text and scales. Default to _dejavu/DejaVuSans.ttf_
* **fontsize**
Font size for text and scales. Default to _8_
* **noalign**
Can be used to disable resync time on each frame start. Default to _no_, unless **started** given where it defaults to yes.
* **started**
A start time for the first frame can be given (UTC time in ISO format) instead of using the current time. Force **noalign** to _true_. Useful for post-processing recorded iq-files for example.

## Header
A **header** subsection is available inside the **output** section to add infos to the header in the image.
The header subsection is introduced with the **header** keyword.

* **title**
A title string can be given. Defaulting to a standard string with the base frequency.
* **callsign**
Optionally show your callsign.
* **qth**
Optionally show your QTH
* **receiver**
Optionally give a short string about your receiver
* **antenna**
Optionally give a short string about your antenna

# Upload section
The upload section specifies parameters where to store or upload the generated images. It can either contain a single configuration, or multiple configurations.

There is a mandatory **type** parameter for every configuration. The remaining, mandatory or optional parameters depend on the type.
An optional **verbose** parameter is honored by most type.
The output section starts with the **upload** key.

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
Its **type** is _local_

All parameter are optional.
* **dir**
The directory where to same the image. Otherwise, the current working dir is used.

      type: local
      dir: /path/to/dir

## SCP upload
SCP uploader pushes the images over scp to a remote host. Currently only certificate based authentication without passphrase is supported.
The **type** is _scp_.

All parameter are optional.
* **host**
The IP or hostname of the server, default value is _localhost_
* **port**
The ssh port, default to _22_.
* **user**
The ssh user, defaulting to current user
* **dir**
The remote directory, defaulting to home directory

      type: scp
      host: sshserver.net
      port: 22
      user: qrssuser
      dir: /srv/www/qrss

## FTP upload
FTP uploader pushes the image over ftp to a remote host. Plain ftp as well as secure ftps are supported.
The **type** is _ftp_. _ftps_ is supported as type as a shortcut for _implicit_ **ssl** on **port** _990_.

All parameter are optional but in practice **host**, **user** and **password** have to be set.

* **host**
The IP or hostname of the server, default value is _localhost_.
* **port**
The ssh port, default to _21_ (unless implicit ftps used, in which case default to port _990_)
* **user**
The ssh user, defaulting to empty
* **password**
The user's password on the host to empty
* **dir**
The remote directory, defaulting to home directory
* **ssl**
To configure secure ftp. Valid values: _none_ (default), _implicit_ or _explicit_. Implicit changes the default port to 990. Explicit ftps is the most common secure ftp
* **insecure** to allow self-signed ssl certs. Default to _no_. Doesn't allow certs with wrong domain.
* **disableepsv** to disable the EPSV command and use the old PASV instead. This is needed with some routers/modems/firewall that don't understand the EPSV FTP command.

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