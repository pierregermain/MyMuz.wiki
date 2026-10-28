First import using browser `<domain>/transfer-music`

and get `<your-url>`

1. Navigate to the streamrip repo:
```
z nathom-streamrip
```

2. Fetch PR #998 from GitHub:
```
git fetch origin pull/998/head:pr-998
```

3. Checkout the PR branch:
```
git checkout pr-998
```

4. Install streamrip in editable mode (so changes are live):
```
pip uninstall streamrip -y
pip install -e .
```
  
6. Download a test track:
```
rip -ndb --folder . url <your-url>
```