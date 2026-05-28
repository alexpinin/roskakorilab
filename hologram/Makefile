.PHONY: help run cert

help: ## show available recipes
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-20s\033[0m %s\n", $$1, $$2}'

run: ## run local server
	@.venv/bin/python3 server.py

cert: ## generate self hosted certificates
	@rm -r '.cert' || true
	@mkdir '.cert'
	@openssl req -x509 -nodes -newkey rsa:2048 \
	  -keyout .cert/key.pem \
	  -out .cert/cert.pem \
	  -days 7 \
	  -subj "/CN=US" \
	  -addext "keyUsage=digitalSignature,keyEncipherment,keyCertSign"

install: ## setup virtual environment and install dependencies
	@python3 -m venv .venv
	@.venv/bin/pip install -r requirements.txt
	@make cert
