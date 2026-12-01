```
#!/bin/bash

# === source or define your 6 report functions above this point ===

main_menu() {
    while true; do
        echo ""
        echo "============================="
        echo "    Master Report Picker"
        echo "============================="
        echo "  1) Directory Contents Report"
        echo "  2) Disk Usage Report"
        echo "  3) Permissions Report"
        echo "  4) Resource Usage Report"
        echo "  5) Script Inventory Report"
        echo "  6) User Activity Report"
        echo "  7) Exit"
        echo "============================="
        read -rp "Select a report [1-7]: " choice

        case $choice in
            1) directory_contents_report ;;
            2) disk_usage_report ;;
            3) permissions_report ;;
            4) resource_usage_report ;;
            5) script_inventory_report ;;
            6) user_activity_report ;;
            7) echo "Goodbye."; break ;;
            *) echo "Invalid option. Please enter a number 1-7." ;;
        esac
    done
}

main_menu
```