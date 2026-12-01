Report shows currently logged-in users, lists all system users from /etc/passwd, identifies which users have home directories, and scans /var/log/auth.log for failed login attempts.

`user_activity_report() {`
    `echo "============================="`
    `echo "    User Activity Report"`
    `echo "    $(date)"`
    `echo "============================="`
    `echo ""`

    `echo "--- Currently Logged In ---"`
    `w`
    `echo ""`

    `echo "--- Local User Accounts ---"
    `while IFS= read -r line; do`
        `uid=$(echo "$line" | cut -d: -f3)`
        `if [[ $uid -ge 1000 ]]; then`
            `name=$(echo "$line" | cut -d: -f1)`
            `home=$(echo "$line" | cut -d: -f6)`
            `if [[ -d "$home" ]]; then`
                `status="home exists"`
            `else`
                `status="home MISSING"`
            `fi`
            `echo "  $name | UID: $uid | $home | $status"`
        `fi`
    `done < /etc/passwd`
    `echo ""`

    `echo "--- Failed Login Attempts (last 10) ---"`
    `if [[ -r /var/log/auth.log ]]; then`
        `grep "Failed password" /var/log/auth.log | tail -10`
        `echo ""`
        `echo "  Total failed attempts: $(grep -c "Failed password" /var/log/auth.log)"`
    `else`
        `echo "  Cannot read /var/log/auth.log (try running with sudo)"`
    `fi`
`}`