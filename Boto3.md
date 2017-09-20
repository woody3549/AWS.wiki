# Test SES mailing
`import boto.ses`

`conn = boto.ses.connect_to_region('eu-west-1')`
`conn.send_email(`
       `'toto@email.fr',`
       `'Your subject',`
       `'Body here',`
       `['titi@email.fr'])`