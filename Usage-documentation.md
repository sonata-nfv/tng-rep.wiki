This page has the usage documentation for the Service Platform Repository module.

The tng-rep REST API endpoints are coded in [these](https://github.com/sonata-nfv/tng-rep/blob/master/config.ru) files. The following pages give the details of the implemented REST API.

The base `URL` used throughout this documentation (`<base URL>` from here on) is in the form of `http://<service platform url>/records`.

* [[Network Services Records|Network services records usage]]
* [[Network Slices records|Network slices records usage]]
* [[VNF records|VNF records usage]]

# Build and install
## Install
Installing the Records is really easy. You'll need:

1. the [ruby](http://www.ruby-lang.org) programming language: we prefer doing this by using a version manager tool such as [rvm](https://rvm.io) or [rbenv](http://rbenv.org) (we are using version **2.2.3**);
1. in each one of the subfolders, just run:
  1. `bundle install`
  1. please follow each specific folder's instructions on which environment variables to set
  1. `rale start`

Installation can also be done using [son-install](https://github.com/sonata-nfv/son-install).
