S3 Bucket:
Select your Region.
In searchbar, type S3 and click S3 bucket.
Click Create bucket and name the bucket (This will be the bucket used in 0-Auth.tf script).
Click Orange button.

Create folder in termainal (macOS) or bash (windows).
Copy from another folder or create 0-Auth.tf (Bucket,Key,Region)(Change Name)(Path)(Location). Click Save
Copy from another folder or create VPC.tf (Resource name "aws_vpc") Change string to any name ("sunday-funday-vpc").
Name Tags for easy identification.
Terraform I(V)PAD
Confirm creations in AWS Console.
Add 2-Subnets to Output.tf inside folder.
Make edits for example vpc.id, az, cidr block. Make sure editor for example the VSC, and AWS console matches by going down the list of files.


ASG/SNS/Topic/Notification:
In the AWS Console type EC2 in the searchbar. Click on EC2.
Scroll down and Click ASG.
Select ASG.
Move cursor down to Activity and Click Create Notification. (This is to notify you of stuff that happens in your account).
Click Create Topic.
Send a notication to -> terraform-asg-3025  with these recipients -> computer81@gmail.com
Click Orange Button
3 Green successful messages should appear.
Go to email, possibly spam folder and confirm.
Go to instance state and terminate instances.
Check to see if ASG (Auto Scaling Group) is recording the events. You can look at email to see if you have any notifications or scaled events for changes.
