```
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum install google-authenticator
```

Run `google-authenticator`, selecting for time based, update user config, can disallow multiple uses of tokens for additional security, no need to change time-skew, and we can enable rate-limiting.

/etc/pam.d/sshd insert
```
auth required pam_google_authenticator.so nullok
```

/etc/ssh/sshd_config update and insert
```
ChallengeResponseAuthentication yes
AuthenticationMethods publickey,keyboard-interactive
```