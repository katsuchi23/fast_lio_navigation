# Git Upload Guide

## 📦 Preparing Your Repository for GitHub

This guide will help you upload your complete LiDAR navigation workspace to GitHub.

---

## 🎯 Pre-Upload Checklist

### Files Created
- ✅ Main workspace README: `src/README.md`
- ✅ Workspace .gitignore: `src/.gitignore`
- ✅ FAST_LIO README: `FAST_LIO/README.md`
- ✅ FAST_LIO_LOCALIZATION README: `FAST_LIO_LOCALIZATION/README.md`
- ✅ pcd2pgm README: `pcd2pgm/README.md`

### What to Include
- ✅ Source code (`src/` directory)
- ✅ Configuration files (`config/` directories)
- ✅ Launch files (`launch/` directories)
- ✅ Documentation (README files)
- ✅ License files

### What to Exclude (via .gitignore)
- ❌ Build artifacts (`build/`, `install/`, `log/`)
- ❌ Large data files (optional: `*.pcd`, `rosbag2_*/`)
- ❌ IDE files (`.vscode/`, `.idea/`)
- ❌ Python cache (`__pycache__/`, `*.pyc`)

---

## 🚀 Step-by-Step Upload Instructions

### 1. Initialize Git Repository

```bash
cd ~/ws_livox/src

# Initialize git if not already done
git init

# Check status
git status
```

### 2. Review .gitignore

Check that `.gitignore` is properly excluding build artifacts:

```bash
cat .gitignore
```

The `.gitignore` should already be configured. Key exclusions:
- `build/`, `install/`, `log/`
- `*.pyc`, `__pycache__/`
- IDE files

### 3. Decide on Large Files

**Option A: Include rosbag and PCD map (recommended for demo)**
```bash
# These files will be uploaded
# - PCD/mapping.pcd (~66MB)
# - rosbag2_2025_09_08-15_50_47/ (~181MB)
```

**Option B: Exclude large files**
```bash
# Add to .gitignore
echo "*.pcd" >> .gitignore
echo "rosbag2_*/" >> .gitignore
```

### 4. Stage All Files

```bash
cd ~/ws_livox/src

# Add all files
git add .

# Check what will be committed
git status

# If you see build/install/log, they shouldn't be there
# Make sure .gitignore is working
```

### 5. Create Initial Commit

```bash
git commit -m "Initial commit: ROS2 LiDAR Navigation Workspace

- FAST_LIO: LiDAR-Inertial Odometry
- FAST_LIO_LOCALIZATION: Localization framework
- pcd2pgm: PCD to PGM converter
- livox_ros_driver2: Livox LiDAR driver

All packages migrated to ROS2 Humble
Includes Mid-360 configurations and documentation"
```

### 6. Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `lidar-navigation-ros2` (or your choice)
3. Description: "Complete ROS2 workspace for LiDAR SLAM, localization, and navigation with Livox Mid360"
4. Choose: **Public** or **Private**
5. Do **NOT** initialize with README (we have our own)
6. Click **Create repository**

### 7. Push to GitHub

```bash
# Add remote (replace YOUR_USERNAME and REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# For example:
# git remote add origin https://github.com/katsuchi23/lidar-navigation-ros2.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### 8. Verify Upload

Visit your GitHub repository page and verify:
- ✅ All source directories are present
- ✅ README.md displays properly
- ✅ No `build/`, `install/`, or `log/` directories
- ✅ Configuration files are present

---

## 🔍 What Gets Uploaded

### Directory Structure
```
your-repo/
├── README.md                    # Main documentation
├── .gitignore                   # Git ignore rules
│
├── FAST_LIO/                    # Odometry package
│   ├── README.md
│   ├── CMakeLists.txt
│   ├── package.xml
│   ├── config/
│   ├── launch/
│   ├── src/
│   └── include/
│
├── FAST_LIO_LOCALIZATION/       # Localization package
│   ├── README.md
│   ├── LOCALIZATION_USAGE.md
│   ├── CMakeLists.txt
│   ├── package.xml
│   ├── config/
│   ├── launch/
│   ├── scripts/
│   ├── src/
│   ├── include/
│   ├── PCD/                     # May include map file
│   └── rosbag2_*/               # May include demo data
│
├── pcd2pgm/                     # Map converter
│   ├── README.md
│   ├── CMakeLists.txt
│   ├── package.xml
│   ├── config/
│   ├── launch/
│   └── src/
│
└── livox_ros_driver2/           # LiDAR driver (submodule)
    └── (linked to external repo)
```

---

## 📝 Recommended Repository Settings

### After Upload

1. **Add Topics** (Repository Settings → Topics):
   - `ros2`
   - `lidar`
   - `slam`
   - `localization`
   - `navigation`
   - `livox`
   - `fast-lio`
   - `point-cloud`

2. **Create Releases**:
   - Tag: `v1.0.0`
   - Title: "Initial ROS2 Humble Release"
   - Description: Summary of features

3. **Enable Discussions** (optional):
   - Good for Q&A and community support

4. **Add License File**:
   ```bash
   # If not already present
   # Check individual package licenses
   ```

---

## 🔄 Future Updates

### To Update Your Repository

```bash
cd ~/ws_livox/src

# Check changes
git status

# Stage changes
git add .

# Commit with message
git commit -m "Update: description of changes"

# Push to GitHub
git push
```

### Common Update Scenarios

```bash
# Add new configuration
git add FAST_LIO_LOCALIZATION/config/new_sensor.yaml
git commit -m "Add configuration for new sensor"
git push

# Update documentation
git add FAST_LIO/README.md
git commit -m "Update FAST_LIO documentation"
git push

# Fix bug
git add FAST_LIO_LOCALIZATION/src/laserMapping.cpp
git commit -m "Fix: correct timestamp handling"
git push
```

---

## 📊 Repository Size Guidelines

### Current Estimated Sizes

Without large files (~50-100 MB):
- Source code
- Configurations
- Documentation

With large files (~300-400 MB):
- Source code
- Configurations
- Documentation
- Sample PCD map (~66 MB)
- Sample rosbag (~181 MB)

### GitHub Limits

- File size: Up to 100 MB (warning) / 2 GB (hard limit with LFS)
- Repository: No strict limit, but keep under 5 GB
- Recommended: Use Git LFS for files > 50 MB

### Using Git LFS (if needed)

For very large files:

```bash
# Install Git LFS
sudo apt install git-lfs
git lfs install

# Track large files
git lfs track "*.pcd"
git lfs track "*.db3"

# Add .gitattributes
git add .gitattributes
git commit -m "Add Git LFS tracking"
```

---

## ✅ Final Checklist

Before pushing to GitHub:

- [ ] README.md files are complete and accurate
- [ ] .gitignore is properly configured
- [ ] No sensitive information (passwords, API keys) in code
- [ ] Build artifacts are excluded
- [ ] License files are present
- [ ] Repository name is descriptive
- [ ] All submodules are properly configured
- [ ] Documentation links are correct
- [ ] Example data paths are updated (if included)

---

## 🎉 After Upload

Your repository is now ready for:

1. **Sharing with collaborators**
2. **Using on different machines**
3. **Contributing to open source**
4. **Portfolio/resume showcase**
5. **Community feedback**

### To Clone on Another Machine

```bash
# Clone your repository
git clone --recursive https://github.com/YOUR_USERNAME/REPO_NAME.git ~/new_lidar_ws/src

# Navigate and build
cd ~/new_lidar_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

---

## 📧 Need Help?

- Git basics: https://git-scm.com/doc
- GitHub guides: https://guides.github.com/
- Git LFS: https://git-lfs.github.com/

---

**Good luck with your repository! 🚀**
