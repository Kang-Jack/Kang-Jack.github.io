---
layout: post
title: ManageYourPhotosRepo
order: 3
description: Sync your photo selection across devices and backup storages with a foto file list baseline.
tags: [.NET, Cross-Platform, Photography, Photo Management, Backup, Sync, Personal Tool]
img: ManageYourPhotosRepo-title-picture.png
tech: "C# · .NET 8 · Windows, macOS & Linux"
links: '<a href="https://github.com/Kang-Jack/ManageYourPhotosRepo">GitHub</a>'
permalink: /projects/manage-your-photos-repo/
repo: https://github.com/Kang-Jack/ManageYourPhotosRepo
---

C# · .NET 8 · Windows, macOS & Linux
{: .meta}

A cross-platform .NET solution for managing photo collections across multiple devices and storage locations.

If you like taking photos, you may back up your photos in different places and devices — managing photos on a laptop, processing on a desktop, backing up to USB drives. Picking and deleting photos in one place then requires updating all other locations, and keeping them consistent everywhere can be challenging.

This tool allows you to create a selected photo list file by automatically scanning your working folder (including subfolders), then clean up other locations based on the selected photo list file. The foto file list baseline carries your keep/delete selection between devices and storages, so the same choices can be applied to every backup safely and easily, instead of culling the same photos again and again on each device.

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
一个跨平台的 .NET 解决方案，用于管理分布在多台设备和多个存储位置上的照片收藏。<br><br>如果你喜欢摄影，你可能会把照片备份在不同的地方和设备上——在笔记本上管理照片、在台式机上处理、备份到 U 盘。在一个地方挑选和删除照片后，还需要更新所有其他位置，要在各处保持一致并不容易。<br><br>这个工具可以自动扫描你的工作文件夹（包括子文件夹），生成一份选定的照片列表文件，然后根据这份列表清理其他位置。照片文件列表基线把你的保留/删除选择在设备和存储之间传递，同样的选择可以安全、轻松地应用到每一份备份，而不必在每台设备上反复挑选同一批照片。
</div>

## Usage modes

- **Create baseline list** (default): creates a photo list based on the baseline folder, subfolders included, and saves the list to the user desktop
- **Clean mode** (`--clean "foto list full path"`): cleans the target folder based on the photo list; removed photos are moved to a `removed` subfolder for manual review
- **Compare mode** (`--compare "foto list full path"`): generates a comparison report for baseline and target folders, with separate reports for missing files

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>使用模式</b><br>• <b>创建基线列表</b>（默认）：根据基线文件夹（含子文件夹）创建照片列表，并把列表保存到用户桌面<br>• <b>清理模式</b>（<code>--clean "foto list full path"</code>）：根据照片列表清理目标文件夹；移除的照片会移到 <code>removed</code> 子文件夹，供人工复核<br>• <b>比较模式</b>（<code>--compare "foto list full path"</code>）：生成基线与目标文件夹的比较报告，并为缺失文件生成单独报告
</div>

## Structure

- **PhotoManagement.Core**: core business logic and storage abstractions (.NET 8 class library)
- **PhotoManagement.CLI**: command-line interface, output `foto_list.exe` for backward compatibility
- **PhotoManagement.UI**: cross-platform GUI with visual directory selection and baseline management
- **Legacy foto_list**: original implementation, maintained for backward compatibility

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>结构</b><br>• <b>PhotoManagement.Core</b>：核心业务逻辑与存储抽象（.NET 8 类库）<br>• <b>PhotoManagement.CLI</b>：命令行界面，输出 <code>foto_list.exe</code> 以保持向后兼容<br>• <b>PhotoManagement.UI</b>：跨平台图形界面，支持可视化目录选择与基线管理<br>• <b>旧版 foto_list</b>：原始实现，为向后兼容而保留维护
</div>

## Key features

- Cross-platform: Windows, macOS, and Linux support with .NET 8
- Safe operations: removed photos are moved to `removed` subfolders for manual review
- Multiple storage backends: file system, with database and cloud planned
- Comprehensive testing: 150+ unit tests
- MIT licensed

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>主要特性</b><br>• 跨平台：基于 .NET 8，支持 Windows、macOS 和 Linux<br>• 操作安全：移除的照片会移到 <code>removed</code> 子文件夹，供人工复核<br>• 多种存储后端：文件系统，数据库与云存储在规划中<br>• 测试全面：150+ 个单元测试<br>• MIT 许可证
</div>

[GitHub repo](https://github.com/Kang-Jack/ManageYourPhotosRepo)
