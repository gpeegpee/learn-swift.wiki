## Ubuntu
```bash
#> wget https://swift.org/builds/swift-5.0.1-release/ubuntu1804/swift-5.0.1-RELEASE/swift-5.0.1-RELEASE-ubuntu18.04.tar.gz
#> tar xfz swift-5.0.1-RELEASE-ubuntu18.04.tar.gz
#> sudo mv swift-5.0.1-RELEASE-ubuntu18.04 /usr/share/swift

#> vi ~/.zshrc
Add export PATH=/usr/share/swift/usr/bin:$PATH

#> sudo apt-get install clang
#> sudo apt-get install libcurl3 libpython2.7 libpython2.7-dev
#> sudo apt-get install libcurl4-openssl-dev
#> swift build -c release //in sourcekitten directory
```
