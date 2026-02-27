# WEB-SERVER-PROJECT
Perl
#!/usr/bin/perl
use strict;
use warnings;
use IO::Socket::INET;
use POSIX qw(strftime);
use MIME::Base64;

my $port = 8080;
my $log_file = "server_log.txt";

# ============================
# LOG FUNCTION
# ============================
sub write_log {
    my ($message) = @_;
    open(my $fh, '>>', $log_file);
    print $fh "[" . strftime("%Y-%m-%d %H:%M:%S", localtime) . "] $message\n";
    close($fh);
}

# ============================
# CREATE SERVER
# ============================
my $server = IO::Socket::INET->new(
    LocalPort => $port,
    Type      => SOCK_STREAM,
    Reuse     => 1,
    Listen    => 10
) or die "Cannot start server on port $port\n";

print "🚀 Braj Mini Web Server running at http://localhost:$port\n";
write_log("Server started on port $port");

# ============================
# HANDLE CLIENTS
# ============================
while (my $client = $server->accept()) {
    my $request = "";
    while (<$client>) {
        $request .= $_;
        last if /^\r?\n$/;
    }

    write_log("Incoming request");

    if ($request =~ m|GET / HTTP|) {
        send_response($client, home_page());
    }
    elsif ($request =~ m|GET /time HTTP|) {
        send_response($client, time_page());
    }
    elsif ($request =~ m|GET /api HTTP|) {
        send_json($client);
    }
    elsif ($request =~ m|GET /secure HTTP|) {
        handle_auth($client, $request);
    }
    else {
        send_response($client, not_found());
    }

    close($client);
}

# ============================
# RESPONSE FUNCTIONS
# ============================
sub send_response {
    my ($client, $content) = @_;
    print $client "HTTP/1.1 200 OK\r\n";
    print $client "Content-Type: text/html\r\n";
    print $client "Content-Length: " . length($content) . "\r\n";
    print $client "\r\n";
    print $client $content;
}

sub send_json {
    my ($client) = @_;
    my $json = '{"status":"success","message":"Hello from Braj API"}';

    print $client "HTTP/1.1 200 OK\r\n";
    print $client "Content-Type: application/json\r\n";
    print $client "Content-Length: " . length($json) . "\r\n";
    print $client "\r\n";
    print $client $json;
}

# ============================
# BASIC AUTH
# ============================
sub handle_auth {
    my ($client, $request) = @_;
    my $valid = encode_base64("admin:password", "");

    if ($request =~ /Authorization: Basic (.+)/) {
        if ($1 eq $valid) {
            send_response($client, "<h1>🔐 Authorized Access</h1>");
            return;
        }
    }

    print $client "HTTP/1.1 401 Unauthorized\r\n";
    print $client "WWW-Authenticate: Basic realm=\"Secure Area\"\r\n\r\n";
}

# ============================
# HTML PAGES
# ============================
sub home_page {
    return <<'HTML';
<html>
<head><title>Braj Server</title></head>
<body style="font-family:Arial;background:#111;color:#0f0;">
<h1>🚀 Welcome to Braj Mini Web Server</h1>
<ul>
<li><a href="/time">Current Time</a></li>
<li><a href="/api">API Endpoint</a></li>
<li><a href="/secure">Secure Area</a></li>
</ul>
</body>
</html>
HTML
}

sub time_page {
    my $time = strftime("%Y-%m-%d %H:%M:%S", localtime);
    return "<h1>🕒 Current Server Time: $time</h1>";
}

sub not_found {
    return "<h1>404 - Page Not Found</h1>";
}
