# starship-config

```bash
brew install starship

mkdir ~/.config

touch ~/.config/starship.toml
```

```toml
add_newline = false

format = """
$directory
$character"""

[directory]
format = "[$path]($style)"
style = "bold #8ec9bd"
truncation_length = 3
truncate_to_repo = false

[character]
success_symbol = "[❯](bold #8ec9bd)"
error_symbol = "[❯](bold red)"
```

<img width="155" height="71" alt="Screenshot 2026-12-06 at 11 52 17 PM" src="https://github.com/user-attachments/assets/bacef008-d91c-4794-a36d-dcad8fe8f4e5" />
