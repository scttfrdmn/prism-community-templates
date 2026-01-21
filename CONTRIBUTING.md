# Contributing to Prism Community Templates

Thank you for your interest in contributing! This guide will help you submit high-quality templates to the community.

## 📝 Submission Process

### 1. Fork and Clone

```bash
git clone https://github.com/YOUR_USERNAME/prism-community-templates.git
cd prism-community-templates
```

### 2. Create Your Template

Choose the appropriate category directory:

```
templates/
├── bioinformatics/       # Genomics, proteomics, etc.
├── machine-learning/     # ML frameworks, GPU setups
├── specialized-software/ # MATLAB, QGIS, domain tools
├── data-engineering/     # ETL, data processing
└── web-development/      # Web frameworks
```

Create your template file:

```bash
# Example: templates/bioinformatics/my-template.yml
touch templates/bioinformatics/genomics-pipeline.yml
```

### 3. Template Structure

Your template must follow the Prism template schema with community-specific metadata:

```yaml
name: "Your Template Name"
slug: "your-template-slug"
description: "Brief description"
long_description: |
  Detailed multi-line description of your template.
  Include use cases and key features.

author: "Your Name or Organization"
version: "1.0.0"
base: "ubuntu-24.04"

# Community metadata (REQUIRED)
community:
  author: "github-username"
  maintainer_email: "your@email.com"
  repository: "https://github.com/youruser/yourrepo"
  license: "MIT"  # or Apache-2.0, GPL-3.0, etc.
  keywords: ["genomics", "bioinformatics", "ngs"]
  category: "bioinformatics"
  
  # Versioning
  template_version: "1.0.0"
  prism_min_version: "0.5.0"
  
  # Support
  documentation_url: "https://github.com/youruser/yourrepo/wiki"
  issues_url: "https://github.com/youruser/yourrepo/issues"

# Connection type
connection_type: "ssh"

# Standard template fields
package_manager: "apt"
complexity: "moderate"
category: "Research Tools"
architecture: "x86_64"
icon: "🧬"
color: "#2E86AB"

packages:
  system:
    - "build-essential"
    - "curl"
  # ... more packages

users:
  - name: "researcher"
    groups: ["sudo"]
    shell: "/bin/bash"

ports:
  - 22

post_install: |
  #!/bin/bash
  set -e
  echo "Installing template..."
  # Your installation commands

instance_defaults:
  ports: [22]
  root_volume_gb: 30

tags:
  type: "research"
  purpose: "bioinformatics"
```

### 4. Test Your Template

**Local Validation:**

```bash
# Validate template syntax and schema
prism templates validate templates/bioinformatics/my-template.yml

# Test launch (dry-run)
prism launch my-template test-instance --dry-run
```

**Real Testing:**

```bash
# Launch actual instance for testing
prism launch my-template test-instance --size M

# Verify everything works
prism workspace ssh test-instance

# Clean up
prism workspace delete test-instance
```

### 5. Submit Pull Request

```bash
git add templates/bioinformatics/my-template.yml
git commit -m "Add genomics pipeline template"
git push origin main
```

Open a Pull Request on GitHub. Our CI/CD will automatically:
- Validate template schema
- Run security scans
- Check for dangerous commands
- Estimate costs

## 🔒 Security Requirements

### ✅ Allowed

- Standard package installations (apt, dnf, conda, pip)
- Configuration file creation
- User and group management
- Service setup (systemd)
- Git operations
- Standard development tools

### ❌ Prohibited

- **Dangerous commands**: `rm -rf /`, `dd`, `mkfs`, fork bombs
- **Remote script execution**: `curl URL | bash`, `wget URL | sh`
- **Secrets**: API keys, passwords, private keys
- **Malicious URLs**: Downloading from untrusted sources
- **System destruction**: Disk formatting, partition deletion

### Cost Guidelines

- Estimate monthly cost in template description
- Warn if configuration exceeds $100/month
- Use appropriate instance sizes
- Document storage requirements

## 📋 Template Checklist

Before submitting, ensure:

- [ ] Template validates with `prism templates validate`
- [ ] All required community metadata fields present
- [ ] License declared
- [ ] Author information accurate
- [ ] No secrets or credentials in template
- [ ] Tested on at least one AWS region
- [ ] Documentation URL provided (wiki, README, etc.)
- [ ] Clear description of template purpose
- [ ] Cost estimation included
- [ ] Security scan passes (CI will check)

## 📖 Best Practices

### Naming

- **Template name**: Clear, descriptive ("Genomics Analysis Pipeline")
- **Slug**: Lowercase, hyphens ("genomics-pipeline")
- **File name**: Match slug ("genomics-pipeline.yml")

### Documentation

- Include long_description with use cases
- Link to external documentation
- Provide example launch commands
- List prerequisites

### Configuration

- Use template parameters for customization
- Provide sensible defaults
- Document all parameters
- Use conditionals for optional features

### Performance

- Choose appropriate instance sizes
- Use ARM architecture when possible (cost savings)
- Enable idle detection for cost optimization
- Document resource requirements

## 🐛 Reporting Issues

Found a bug in a community template?

1. Check if issue already exists
2. Open a new issue with:
   - Template name and version
   - Steps to reproduce
   - Expected vs actual behavior
   - AWS region and instance type
   - Error messages/logs

## 🤝 Review Process

1. **Automated Checks** (immediate):
   - Schema validation
   - Security scanning
   - Cost estimation

2. **Manual Review** (1-3 days):
   - Code quality
   - Documentation completeness
   - Security best practices
   - Cost reasonableness

3. **Approval**:
   - Merged and tagged as "community" trust level
   - May be promoted to "verified" after testing

## 📜 License

By contributing, you agree that your templates will be licensed under MIT License unless explicitly stated otherwise in the template file.

## 💬 Questions?

- Open a [Discussion](https://github.com/scttfrdmn/prism-community-templates/discussions)
- Ask in [Prism Discussions](https://github.com/scttfrdmn/prism/discussions)
- Email: prism@example.com

Thank you for contributing to the Prism community! 🎉