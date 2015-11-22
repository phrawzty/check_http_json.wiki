# Monitor DNS Records with check_http_json and the DNS Check API

<a href="https://www.dnscheck.co/">DNS Check</a> is a web service for monitoring DNS records. It allows you to easily monitor sets of DNS records, including MX, CNAME and NS records without having to configure each individual DNS record within Nagios.

The DNS Check API returns JSON formatted data, so in the examples below, we're using the <a href="https://github.com/phrawzty/check_http_json">check_http_json</a> Nagios plugin to make an API call, parse the data, and return the result to <a href="https://www.nagios.org/">Nagios</a>.

## Example command definition

The following can be used to check the status of DNS record groups:

```
define command {
    command_name    check_dns_record_group
    command_line    $USER1$/check_http_json.rb -u 'https://www.dnscheck.co/api/v1/groups/$ARG1$?api_key=YOUR_API_KEY' -e 'group.status' -r 'pass' -W 'unknown' -C 'fail'
}
```

Replace `YOUR_API_KEY` in the above command with your <a href="https://www.dnscheck.co/api/generate-key">DNS Check API key</a>.

A <a href="https://www.dnscheck.co/dns-record-groups">DNS record group</a> is a logical collection of DNS records. DNS record groups can have a 1:1 correlation with zone files, but this isn't a requirement. For example, if you'd rather group your DNS records by application, like "Mail servers", then you can do that.

# Example service definition

Here's an example service definition for monitoring a DNS record group:

```
define service {
    name                    mail-server-dns-records
    service_description     Mail Server DNS Records
    use                     generic-service
    host_name               mx.example.com
    check_command           check_dns_record_group!YOUR_DNS_RECORD_GROUP
}
```

Replace `YOUR_DNS_RECORD_GROUP` with the UUID of the DNS record group that you wish to monitor. This is the 36-character string that follows `/tests/` in the DNS record group URL. For example, <a href="https://www.dnscheck.co/tests/ea883d67-d9f6-45e3-b3a1-844dd1857824">this DNS record group</a>'s UUID is `ea883d67-d9f6-45e3-b3a1-844dd1857824`.

A more detailed set of instructions, including information on how to monitor individual DNS records can be found in the <a href="https://www.dnscheck.co/nagios">Nagios / DNS Check Integration Guide</a>.