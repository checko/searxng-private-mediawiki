# SearXNG Private MediaWiki Search

This project provides a ready-to-use Docker configuration for **SearXNG** that is patched and pre-configured to search a **private MediaWiki** instance alongside standard internet search engines.

It solves common issues when connecting SearXNG to private, internal MediaWiki servers, including:
- **HTTP Support**: Enables connection to internal servers without HTTPS.
- **Custom URL Logic**: Patches the MediaWiki engine to use `/index.php/Title` instead of the hardcoded `/wiki/Title` path.
- **Full-Text Search**: Configured to perform full-text searches (`srwhat=text`) rather than just title matching.
- **Connectivity**: Fixes `UnsupportedProtocol` errors common in default setups.

## Prerequisites

- **Docker** and **Docker Compose** installed on your machine.
- Access to your private MediaWiki server from the Docker host.

## Installation & Usage

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/checko/searxng-private-mediawiki.git
    cd searxng-private-mediawiki
    ```

2.  **Configure Environment Variables:**
    Copy the example environment file and edit it with your specific details.
    ```bash
    cp .env.example .env
    nano .env
    ```
    
    **Required changes in `.env`:**
    - `SEARXNG_SECRET_KEY`: Set a random secret string for security.
    - `MEDIAWIKI_URL`: The full URL to your MediaWiki server (e.g., `http://192.168.1.100` or `http://wiki.local`).
    - `SEARXNG_PUID` / `SEARXNG_PGID`: (Optional) Update these if your user ID is not 1000 (check with `id` command) to ensure proper file permissions.

3.  **Start the Server:**
    ```bash
    docker compose up -d
    ```

4.  **Access SearXNG:**
    Open your browser and navigate to `http://localhost:8081` (or your server's IP address).

## Configuration Details

### The MediaWiki Patch
This repository includes a custom `mediawiki_custom.py` engine file. This file is mounted into the container at runtime, replacing the default engine. It modifies the URL construction logic to append `/index.php/` instead of `/wiki/`, which is necessary for many standard MediaWiki installations that haven't configured "clean URLs".

### Settings
The `searxng/settings.yml` file is configured to:
- Use environment variables for sensitive data.
- Enable the `privatewiki` engine with `enable_http: true`.
- Set the weight of the private wiki to `2.0` to prioritize its results.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
