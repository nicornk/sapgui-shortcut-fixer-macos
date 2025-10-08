# Release Process

## Prerequisites

1. **Set up PyPI Trusted Publishing** (Recommended - no API tokens needed!)
   
   Go to https://pypi.org/manage/account/publishing/ and add:
   - **PyPI Project Name**: `sapgui-shortcut-fixer-macos`
   - **Owner**: `yourusername` (your GitHub username)
   - **Repository**: `sapgui-shortcut-fixer-macos`
   - **Workflow**: `release.yml`
   - **Environment**: `pypi`

2. **Optional: Set up TestPyPI** (for testing releases)
   
   Go to https://test.pypi.org/manage/account/publishing/ and add the same.

## Creating a Release

### 1. Update Version

Update version in two places:

**`pyproject.toml`:**
```toml
[project]
version = "0.2.0"  # Update this
```

**`src/sap_file_modifier/__init__.py`:**
```python
__version__ = "0.2.0"  # Update this
```

### 2. Commit and Push

```bash
git add pyproject.toml src/sap_file_modifier/__init__.py
git commit -m "Bump version to 0.2.0"
git push origin main
```

### 3. Create GitHub Release

```bash
# Create and push tag
git tag -a v0.2.0 -m "Release version 0.2.0"
git push origin v0.2.0
```

Or create the release via GitHub UI:
1. Go to Releases → Draft a new release
2. Choose tag: `v0.2.0` (create new tag)
3. Release title: `v0.2.0`
4. Describe changes
5. Click "Publish release"

### 4. GitHub Actions Will Automatically:
- ✅ Build the package
- ✅ Publish to PyPI using Trusted Publishing
- ✅ Create release artifacts

## Testing a Release (Optional)

To test before releasing to PyPI:

```bash
# Manually trigger workflow for TestPyPI
# Go to Actions → Release to PyPI → Run workflow
```

Or test locally:

```bash
# Build locally
pip install build
python -m build

# Check the build
ls -la dist/

# Test install from local build
pip install dist/sapgui_shortcut_fixer_macos-0.2.0-py3-none-any.whl
```
