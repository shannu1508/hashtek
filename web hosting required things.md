#### **web hosting using ubuntu/Linux:**



Ngnix/Apache HTTPD

cp

mv

config

putty

WinSCP(SSH)

SSL



#### **web hosting using S3:**



bucket policies::

"""""

{



"Version": "2012-10-17",



"Statement":



\[



{



"Sid": "AllowPublicRead",



"Effect": "Allow",



"Principal": "\*",



"Action": \[



"s3:GetObject"



],



"Resource": "arn:aws:s3::: amazons3deepdive-public/cat.jpeg



}



]

}""""

public ip access(unblock access)

TLS

s3 doesn't support https defaultly so we use TLS(Transport Layer Security)

##### **>>for custom domain**

navigate to route 53(in applauncher/search)>> Hosted Zones >> create record >> recorde name(user choice)>> record type(CNAME) >> value(previous hosted ip/link to redirect) >>hit create record

##### **>>TLS- mainly used to convert http to https domain**

navigate to cloudfront then fill up the necessary things (get certificate online)

