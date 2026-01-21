# Prism Community Templates

Community-contributed templates for [Prism](https://github.com/scttfrdmn/prism) - Share and discover pre-configured research computing environments.

## 🎯 What is This?

This repository is a community-driven collection of Prism templates that extend beyond the core templates bundled with Prism. Researchers can:

- 📦 **Share** custom environment configurations with the community
- 🔍 **Discover** templates for specialized research workflows
- 🤝 **Contribute** templates for niche tools and software
- ⭐ **Learn** from others' environment setups

## 📚 Template Categories

- **Bioinformatics**: Genomics, proteomics, structural biology tools
- **Machine Learning**: Specialized ML frameworks and GPU configurations
- **Specialized Software**: Domain-specific applications (MATLAB, QGIS, etc.)
- **Data Engineering**: ETL pipelines, data processing frameworks
- **Web Development**: Modern web frameworks and stacks

## 🚀 Quick Start

### Using Community Templates

```bash
# Add this repository as a community source (Prism v0.5.0+)
prism templates sources add https://github.com/scttfrdmn/prism-community-templates

# Browse available community templates
prism templates community list

# Install a community template
prism templates community install genomics-pipeline

# Launch instance with community template
prism launch genomics-pipeline my-analysis --size L
```

### Contributing a Template

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed submission guidelines.

**Quick Steps:**

1. Fork this repository
2. Create your template in the appropriate category directory
3. Test your template locally: `prism templates validate your-template.yml`
4. Submit a Pull Request
5. CI/CD validation will run automatically
6. Maintainers will review and merge

## 📋 Template Requirements

✅ **Must Have:**
- Valid Prism template YAML schema
- Clear name and description
- Author information
- License declaration
- Security scan passing

✅ **Should Have:**
- Documentation URL
- Example usage
- Cost estimation
- Tested on at least one AWS region

❌ **Must Not:**
- Include secrets or API keys
- Execute remote scripts without validation
- Use dangerous commands (rm -rf /, dd, etc.)
- Violate AWS terms of service

## 🔒 Security & Trust

### Trust Levels

- **Verified**: Reviewed and approved by Prism maintainers
- **Community**: Passed automated security validation
- **Unverified**: User-provided, use with caution

### Security Scanning

All templates are automatically scanned for:
- Dangerous command patterns
- Embedded secrets or credentials
- Package availability
- Cost estimation (warnings for expensive configs)

See [Security Guidelines](docs/SECURITY.md) for details.

## 📖 Documentation

- [Contributing Guide](CONTRIBUTING.md) - How to submit templates
- [Template Authoring Guide](docs/AUTHORING.md) - Best practices
- [Security Guidelines](docs/SECURITY.md) - Security requirements
- [Community Guidelines](docs/CODE_OF_CONDUCT.md) - Code of conduct

## 🏆 Popular Templates

*Coming soon - templates will be listed here once submitted*

## 🤝 Community

- **Questions?** Open a [Discussion](https://github.com/scttfrdmn/prism-community-templates/discussions)
- **Issues?** Report [here](https://github.com/scttfrdmn/prism-community-templates/issues)
- **Want to help?** See [Contributing](CONTRIBUTING.md)

## 📜 License

This repository is licensed under MIT License. Individual templates may have their own licenses - check each template file.

## 🙏 Acknowledgments

Thanks to all contributors who share their expertise with the research community!

---

**Note**: This repository requires Prism v0.5.0+ for full community template support.