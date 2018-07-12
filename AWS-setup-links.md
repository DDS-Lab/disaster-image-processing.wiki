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

Starting a spot instance from command line. First need to create a .json spec file: 

spot_spec.json

```json
{
  "ImageId": "ami-e580c79d",
  "KeyName": "dssg2018-ddd-keypair",
  "SecurityGroupIds": [ "sg-01c4ea7e" ],
  "SubnetId": "subnet-972d2ddf",
  "InstanceType": "t2.micro",
  "Placement":{
    "AvailabilityZone": "us-west-2a"
  }
}
```

```
aws ec2 request-spot-instances --instance-count 1 --type "one-time" --spot-price 0.2 --launch-specification file://~/AWS/spot_spec.json --profile DSSG2018-ddd-team
```

