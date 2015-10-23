If you have a computer on which you can install Ubuntu Linux version 14.04, whether your own or in Amazon's cloud (see below), switch to the superuser (root) account, and run the following command to install [RVM (Ruby Version Manager)](https://rvm.io/):

```
curl -sSL https://get.rvm.io | bash -s stable --ruby=2.2.2
```

Then switch back to your regular user account and run this command to install the ESaaS courseware:
```
curl -fsSL c9setup.saasbook.info | bash --login && rvm use 2.2.2
```

Or if you want to see what it does before running it, you can replace the second line above with this two-step process, inspecting the file after step 1:

```
curl -fsSL c9setup.saasbook.info > setup.sh
```
…inspect the file…
```
bash --login setup.sh && rvm use 2.2.2
```

If you don't own a computer that boots into Ubuntu, you can use Amazon Elastic Compute Cloud (EC2). The [Amazon Web Services Free Tier](http://aws.amazon.com/free) gives you 1 year of access to a Micro instance, but it may be a bit sluggish when doing the coursework.  You can pay per hour (from $0.03 and up) to get a dedicated Small instance, which would be faster. Even if you use only the free tier, you must have your own Amazon Web Services account, which requires a credit card. If you are using this book in a course, your instructor may be able to get a [grant of AWS educational credits](http://aws.amazon.com/grants/) from Amazon and allocate some of those to you. (We have no connection to Amazon and cannot secure donations for you.) Note that the Kindle edition of the textbook now comes with $10 of AWS credit if purchased in the US Kindle store.

If you've never used EC2 before, MOOC student Jeremy Banks created a helpful [tutorial](https://www.saasbook.info/bookware-vm-instructions/ec2) to get you started.

There is an older Amazon Machine Image (AMI) that has the courseware prepopulated, but it's based on Ruby 1.9.3 and Rails 3.2.16, and is considered **obsolete** as of Fall 2015.  Nonetheless, if you want to use that AMI rather than populating  a "clean" one yourself using the procedure above, here's the information:

AMI IDs: ami-db655cb2 (Region: us-east-1, N. Virginia), ami-803c5fb0 (Region: us-west-2, Oregon)
