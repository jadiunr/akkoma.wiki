## My environment

- VPS: Linode 2GB (Swap: 4GB)
- Email delivery: SendGrid
- Object Storage: Cloudflare R2

## prod.secret.exs example

This one is, well, difficult.

```elixir
import Config

config :pleroma, Pleroma.Web.Endpoint,
   url: [host: "example-akkoma.com", scheme: "https", port: 443],
   http: [ip: {0, 0, 0, 0}, port: 4000],
   secret_key_base: "<<DATA REDACTED>>",
   live_view: [signing_salt: "<<DATA REDACTED>>"],
   signing_salt: "<<DATA REDACTED>>"

config :pleroma, :instance,
  name: "akkoma example",
  email: "admin@example-akkoma.com",
  notify_email: "notifications@example-akkoma.com",
  limit: 5000,
  registrations_open: false,
  invites_enabled: true,
  account_activation_required: true,
  account_approval_required: false,
  healthcheck: true

config :pleroma, :media_proxy,
  enabled: false,
  redirect_on_failure: true
  #base_url: "https://cache.pleroma.social"

config :pleroma, Pleroma.Repo,
  adapter: Ecto.Adapters.Postgres,
  username: "akkoma",
  password: "akkoma",
  database: "akkoma",
  hostname: "db"

# Configure web push notifications
config :web_push_encryption, :vapid_details,
  subject: "mailto:admin@example-akkoma.com",
  public_key: "<<DATA REDACTED>>",
  private_key: "<<DATA REDACTED>>"

config :pleroma, :database, rum_enabled: false
config :pleroma, :instance, static_dir: "/opt/akkoma/instance/static"
config :pleroma, Pleroma.Uploaders.Local, uploads: "/opt/akkoma/uploads"

# Enable Strict-Transport-Security once SSL is working:
config :pleroma, :http_security,
  sts: true

# Configure S3 support if desired.
# The public S3 endpoint (base_url) is different depending on region and provider,
# consult your S3 provider's documentation for details on what to use.
#
config :pleroma, Pleroma.Upload,
 uploader: Pleroma.Uploaders.S3,
 base_url: "https://files.example-akkoma.com"

config :pleroma, Pleroma.Uploaders.S3,
  bucket: "",
  bucket_namespace: nil,
  truncated_namespace: "",
  streaming_enabled: true

# Configure S3 credentials:
config :ex_aws, :s3,
  access_key_id: "<<DATA REDACTED>>",
  secret_access_key: "<<DATA REDACTED>>",
  region: "us-east-1",
  scheme: "https://",
  host: "<<DATA REDACTED>>"

# For using third-party S3 clones like wasabi, also do:
# config :ex_aws, :s3,
#   host: "s3.wasabisys.com"

config :pleroma, Pleroma.Emails.Mailer,
  enabled: true,
  adapter: Swoosh.Adapters.Sendgrid,
  api_key: "<<DATA REDACTED>>"

config :joken, default_signer: "<<DATA REDACTED>>"

config :pleroma, configurable_from_database: true

config :pleroma, Pleroma.Upload, filters: [Pleroma.Upload.Filter.Exiftool, Pleroma.Upload.Filter.Dedupe, Pleroma.Upload.Filter.AnonymizeFilename]
```
