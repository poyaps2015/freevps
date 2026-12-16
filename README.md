# freevps

Windows RDP server hosted on a GitHub Actions runner and reachable through Tailscale.

## Usage

1. Make sure the repository secrets `TAILSCALE_AUTHKEY` and `RDP_PASSWORD` are set.
2. Run the **Windows Cloud RDP** workflow. Set `keepalive_minutes` to the number of
   minutes you need (1-350; the default is 350).
3. Connect to the Tailscale IP shown in step 3 using the `NvdAdmin` account.

## Why the run was cancelled

GitHub-hosted jobs have a hard **6-hour (360-minute)** limit, including setup time,
and the runner VM is discarded when the job ends. The previous keep-alive loop slept
for 2880 minutes (48 hours), so GitHub cancelled it at minute 360. A single
GitHub-hosted job cannot keep a server alive for 48 hours.

The keep-alive step now accepts at most 350 minutes, leaving a safety margin before
the 360-minute limit, and then exits normally so the run succeeds instead of being
cancelled. For sessions longer than six hours, use a self-hosted runner or a
persistent VM.
