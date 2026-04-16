# GitHelp
## Sparse Checkout Management
On my local work machine Sparse Checkout is activated, so my "malicious" code samples are not synchronized locally.

### Initial Setup
This was run inside the root directory of my local repository.
```pwsh
git sparse-checkout init --cone
git sparse-checkout set Resources Attachments Other
```

### Show current setup
```pwsh
git sparse-checkout list
```

### Add a new folder
```pwsh
git sparse-checkout set Resources Attachments Other <newFolder>
```