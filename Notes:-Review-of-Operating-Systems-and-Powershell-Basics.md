# Review of Operating Systems

![image](https://github.com/user-attachments/assets/3395be36-4a6f-4a3c-ad04-01417a31a4b2)

Operating systems are necessary to allow humans to communicate with computers easier

## Linux
 - Generic term that refers to different open-source operating systems that are based on the Linux kernel
 - Kernel was originally created by Linus Torvalds in 1991, and open sources in 1996
 - A kernel is a piece of software that is designed to act as an intermediate layer between low-level hardware and high-level software, such as an operating system
 - Most often used for servers because it's lightweight

One of the most well know Linux distributions
 - Ubuntu is based on the Debian distribution family
 - Kali is also based on the Debian distribution family

Another prominent Linux distribution
 - Fedora - Based on the Red Hat family

Other notable families
 - SUSE, Gentoo, Arch

## Bash

The most commonly used shell in Linux systems is the Bourne-again shell, or Bash. The Bash shell is based on the Bourne shell, known as sh

A shell is, in essence, a user interface. Most often it is used to refer to a text-based interface, also called a command-line interface (CLI)

### Shell Script

Nothing more than multiple Bash commands in sequence

Often used to automate repetitive tasks. They can be run interactively or non-interactively (meaning with or without user input) and can be shared with others

## Windows

Windows is a group of user-friendly most graphical operating system families developed by Microsoft

Microsoft developed the NT kernel and based its OS on DOS. That is why writing commands for Windows differs from Unix-based systems

### Windows Powershell

Powershell is a cross-platform task automation and configuration solution that is made up of a command-line shell, a scripting language, and a configuration management framework
 - Windows Powershell is the new Microsoft shell that combined the old CMD functionality with a new scripting/cmdlet instruction set

# Powershell Basics

Integrated Scripting Environment (ISE)

![image](https://github.com/user-attachments/assets/9606f7c7-910d-486e-bd00-01c8f7daadf7)

![image](https://github.com/user-attachments/assets/099d8434-dfef-4886-aa06-b054ae6b4930)

## Powershell Variables

$ is used for defining and accessing variables in Powershell

![image](https://github.com/user-attachments/assets/ffc9d2c0-522b-4454-8652-3ccecd880211)

![image](https://github.com/user-attachments/assets/3e55bd3f-396d-4e38-8b19-2991c1058db3)

## Powershell Basic Commands

Old style CMD commands and new style Powershell commands both work in Powershell

![image](https://github.com/user-attachments/assets/5ebe0622-78e4-46a1-b135-0ad0d23bf744)

### Powershell & CMD Commands

Get-Alias gives the new style powershell command name of old style CMD command names

![image](https://github.com/user-attachments/assets/accd9883-00bd-45b4-8eee-0a3e02885ac2)

## Execution Policies

Powershell's execution policy is a safety feature that controls the conditions under which PowerShell loads configuration files and runs scripts. It helps prevent the execution of malicious scripts.

`AllSigned`
 - Requires that all scripts and configuration files be signed by a trusted publisher
 - Prompts you before running scripts from publishers that you haven't yet classified as trusted or untrusted
 - Risks running signed but malicious scripts

`Bypass`
 - Nothing is blocked and there are no warnings or prompts

`RemoteSigned`
 - Requires a digital signature from a trusted publisher on scripts and configuration
 - Doesn't require digital signatures on scripts that are written on the local computer

## `RemoteSigned` Execution Policy

Doesn't require digital signatures on scripts that are written on the local computer

![image](https://github.com/user-attachments/assets/57bb27ff-ef78-4450-97c0-0e45c596e3b0)

## Executing Scripts

Both / or \ as a path separator works. However, one way to be cross-platform is to always use /