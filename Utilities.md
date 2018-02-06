### Git pre-commit hook

This pre-commit hook will convert tabs to 4 spaces before you commit:
````
#!/bin/sh
for file in $(git diff HEAD --name-only --cached --diff-filter=ACM); do
    if [ -f "$file" ]; then
        sed -i 's/\t/    /g' "$file" # replace all tabs with four spaces, in-place
        git add "$file"
    else
        echo "Problematic file $file";
    fi
done
````
Stick that into `ceylon.formatter/.git/hooks/pre-commit`, make it executable, finished.

WARNING: This currently doesn't work with paths containing spaces.