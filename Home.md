Welcome to the uls.mit.edu wiki!

Some design documentation to get started.

```
leee@null ~> vos examine contrib.fcc-uls -c sipb.mit.edu | grep MaxQuota
    MaxQuota   10000000 K
```

Our volume has been provided a roomy 10G quota, but the weekly database downloads total to just under a juicy and fat 2.5G. We don't have the space for that. Thankfully, Dropbox does!

![](wiki/img/dropbox-quota.png)

That's right, you read that right - technically 18.5TB of quota, but [Dropbox](https://www.dropbox.com/work) has gifted MIT ___unlimited storage capacity___ according to this [IS&T webpage](https://ist.mit.edu/dropbox). Even with daily transaction files, we would only be using 130G an year - it would take us nearly 150000 years to even think about hitting 18.5TB - by then, I will personally be long gone and dead (and if not, let me just say right now for the record that I appreciate and welcome our robot overlords) and hopefully by then either someone will have taken over this project or made their own, or, somehow, the FCC will have hired me/someone or gotten together a team to get their act together and build and maintain a new and modern website. (Unfortunately... I'm not hopeful about this part.)

Even better, Dropbox provides a [Python module](https://www.dropbox.com/developers/documentation/python), along with examples to upload files and the like ([this example](http://stackoverflow.com/a/23895259) is also a good starting point.)