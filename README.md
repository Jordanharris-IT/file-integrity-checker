# File Integrity Checker

## Project Overview
An AI-assisted cybersecurity application designed to detect potential file modifications through cryptographic hash comparisons.

This project originated from my Google Cybersecurity Professional Certificate coursework and was rebuilt for public deployment.

## Live Demo
[Launch File Integrity Checker](https://jordanharris-it.github.io/file-integrity-checker/)

## Features
- Manual hash comparison
- Automatic file hashing and comparison
- SHA-256, SHA-1, and MD5 support
- Hash input validation
- Clear match and mismatch results
- Local file processing for privacy
- Maximum file size of 50 MB per file

## How to Use
1. Select a comparison method.
2. Choose a hashing algorithm.
3. Enter two hashes or select two files.
4. Click Compare integrity.
5. Review the results.

## Functional Testing
- Matching hashes: Passed
- Mismatched hashes: Passed
- Invalid input validation: Passed
- Matching files: Passed
- Different files: Passed
- SHA-256 comparison: Passed
- SHA-1 comparison: Passed
- MD5 comparison: Passed

## Security Considerations
SHA-256 is recommended for security-sensitive integrity verification. MD5 and SHA-1 are included for educational and legacy compatibility purposes.

A hash mismatch does not necessarily indicate malware, and matching hashes do not guarantee that a file is safe.

## Technologies Used
- HTML
- CSS
- JavaScript
- GitHub Pages
- AI-assisted development

## Skills Demonstrated
- File integrity verification
- Cryptographic hashing concepts
- Functional testing
- Application deployment
- Technical documentation
- Troubleshooting

## Author
Jordan Harris

Google Cybersecurity Professional Certificate Graduate

