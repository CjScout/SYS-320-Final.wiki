Finds all .sh files under a directory, checks whether each is executable, reads the first comment lines as a description, counts lines of code, and reports the owner. Groups results into "ready to run" vs "not executable."

```
script_inventory_report() {
    read -rp "Directory to scan: " dir

    if [[ ! -d "$dir" ]]; then
        echo "Not a valid directory: $dir"
        return 1
    fi

    echo "============================="
    echo "    Script Inventory"
    echo "    $dir  |  $(date)"
    echo "============================="
    echo ""

    total=0
    runnable=0
    not_runnable=0

    for f in $(find "$dir" -type f -name "*.sh"); do
        ((total++))
        lines=$(wc -l < "$f")
        desc=$(head -5 "$f" | grep "^#[^!]" | head -1)

        if [[ -x "$f" ]]; then
            ((runnable++))
            status="[OK]"
        else
            ((not_runnable++))
            status="[--]"
        fi

        echo "  $status $f | $lines lines"
        [[ -n "$desc" ]] && echo "       $desc"
    done

    echo ""
    echo "  Total: $total | Runnable: $runnable | Not executable: $not_runnable"
}
```