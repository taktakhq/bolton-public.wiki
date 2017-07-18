
Bolton is an edge analytics system that enables real time querying of all applications' data in motion, such as full HTTP/S payloads, network traffic, shared libraries, metrics, logs etc. Bolton helps you find the right information, and allows you to search, alert, report, analyze and forward off your application's data in flight.

Developers spend more time running other people's code than their own. However, it's really hard to give your developer peer an easy-to-diagnose way of showing her what you were doing with her code. Bolton endeavors to be kind of a 'Tcpdump for Applications', allowing you to capture all the data traffic in and out of an application, work with the data, diagnose an issue and collaborate with peers.

## Getting Started

Bolton is available via two methods, direct download for Linux x86-64 systems, or a Docker container. The Docker container comes with a few pre-installed items that make it easier to demo, but both options should work equally well. 

### System Requirements
* GNU Linux x86-64, (ie glibc 2.4+ based system, if your system is newer than 2007 you're good)
* Chrome / Firefox 

For best results we recommend using:
1. Ubuntu 16.04LTS (system we actively build/test on, CI/CD for others coming soon)
2. Chrome or Firefox (IE support is coming soon)

### Direct Download

Download and run:
```sh
curl -o bolton http://dl.taktak.io/linux/v0.1a/bolton
chmod 755 ./bolton
./bolton start
```

### Docker container

docker run -p 9999:9999 -it taktak/bolton-demo bash

### Start Bolton

Once you have bolton downloaded, start bolton using `bolton start`, then open your web browser to http://localhost:9999/ and follow directions there. Alternatively continue reading...

## Adding data 
You can easily add data to Bolton by stating the application through `bolton wrap <cmd>`. Here are a few examples:

1. see how `curl` works:
```sh
bolton wrap curl -L https://www.google.com
```
Now, visit http://localhost:9999/events  (assuming you've already ran `bolton start`) and you should be able to see a number of different events, such as the `curl` process starting, loading of necessary shared libraries, socket connect/close with network summary stats, as well as full details of the HTTP transaction (note that we're using HTTPS, no certs and no proxy!). 
* Hover over events to see a description of the event type (each event icon maps to an event type)
* Click on an event to expand it and look at more details 
![expanded event](https://github.com/taktakhq/bolton-public/blob/master/imgs/expanded_event.png)
* Click on any field value on the expanded event to add a filter (added to the filter list on the right hand panel)
* Filters can be added/edited/removed directly from the filter panel 

2. now, let's see how the `aws s3` cli works:
```sh
bolton wrap aws s3 ls s3://bolton-demo/test.txt
```
Now, visit http://localhost:9999/events, you should see something like the screenshot below and notice a few interesting things about the `aws cli`, it:
* spends about 300ms in loading shared libraries, such as `/usr/lib/python3.5/lib-dynload/_json.cpython-35m-x86_64-linux-gnu.so` (may vary in your system)
* spawns the `uname` command, probably to figure out the processor's architecture
* attempts to communicate with the AWS [instance metadata](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-metadata.html) endpoint, if you're not using EC2 this will fail, but it most likely take `1 second` to fail
* finally connects and issues the HTTP request to S3, now you can see that `aws s3 ls` maps to a `GET /?prefix=test.txt&delimiter=%2F&encoding-type=url` 

![aws s3 ls](https://github.com/taktakhq/bolton-public/blob/master/imgs/aws_s3_ls_annotated.png)

3. see how your application works:
```sh
bolton wrap <you application command here>
```
 
## How it works
`bolton wrap` simply sets a few environment variables and calls the given command, similarly to how `time` would run it. The key environment variable set is `LD_PRELOAD=/tmp/bolton/libwrap.so` which instructs the dynamic linker/loaded to load `libwrap.so` before loading any other libraries. This allows `libwrap.so` to interpose certain methods of interest, such as `connect`, `accept`, `SSL_read` etc. Once methods of interest are invoked `libwrap.so` generates events and sends them to `bolton`, listening on `localhost:12345`. By decoupling the components there can be a single `bolton` running on a host and multiple (or all) running applications with `libwrap.so` preloaded. This approach also fits well in the world of containers; `bolton` running on the host (or a container per host) while each containerized application preloads `libwrap.so`


## Uninstall 
Bolton creates temp and log files in `/tmp/bolton`, to uninstall please run the following commands:

```sh
rm /path/to/bolton
rm -rf /tmp/bolton
```

