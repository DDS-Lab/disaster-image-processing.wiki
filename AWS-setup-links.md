Setting up an instance with a Jupyter notebook:

https://docs.aws.amazon.com/mxnet/latest/dg/setup-jupyter-configure-server.html

Cost explorer (use per tag option):

https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-explorer-what-is.html

(or use the ec2 usage calculator - both for compute time and volume storage)

Deep Learning AMIs:
https://docs.aws.amazon.com/dlami/latest/devguide/options.html


Resizing Volumes on AWS:
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/console-modify.html
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/recognize-expanded-volume-linux.html

Starting a spot instance from command line:

```
aws ec2 request-spot-instances --instance-count 1 --type "one-time" --spot-price 0.2 --launch-specification file://~/AWS/spot_spec.json --profile DSSG2018-ddd-team
```
