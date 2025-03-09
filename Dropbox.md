# doit dropbox enable
dropbox must first be enabled before any of the following commands can be used
This will also guide you through the authentication process

`doit dropbox enable`

# doit dropbox whoami
displays the email address of the currently connected account

`doit dropbox whoami`

# doit dropbox upload
uploads all the files in the .doit directory to dropbox
note that this does not delete files that exist on dropbox but not locally

`doit dropbox upload`

## the flag `--clear` will first delete all the files in dropbox before continuing with the upload

# doit dropbox download
downloads all files from dropbox to the .doit directory
note that this does not delete files that exist locally but not on dropbox. use `doit removelist` for this

`doit dropbox download`

# doit dropbox disable
disables dropbox and removes authentication

`doit dropbox disable`