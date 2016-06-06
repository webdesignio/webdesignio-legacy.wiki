The deployment of webdesignio websites should be modular. It consists of seperate drivers, that can be configured using the API. For the first version, we only support one driver for Amazon's S3. Later, a driver for Github pages or FTP servers might be interesting.

# Amazon S3 driver

This driver simply copies static files to a specified bucket on Amazon's S3.