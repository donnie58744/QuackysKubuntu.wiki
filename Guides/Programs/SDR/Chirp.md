# Chirp
## Compile
```bash
sudo nala install python3-wxgtk4.0 pipx
pipx install --system-site-packages ./dep/chirp-20240618-py3-none-any.whl
pipx ensurepath
sudo usermod -a -G tty $USER
# Reboot
```

- To run **Chirp**
    ```bash
    chirp
    ```