Welcome to the DBAid wiki!

# Overview
DBAid is a collection of scripts/utilities to assist with monitoring and managing Microsoft SQL Server. Components of DBAid require a [Nagios](https://www.nagios.org/) + [Checkmk](https://mathias-kettner.com/) infrastructure to be installed & configured.

DBAid is only completely working on Windows right now. Work is underway to add compatibility for SQL Server on Linux.

# [Copyright Notice](./Copyright-Notice)

# [Development Guidelines](./Development-Guidelines)
* [Windows Development Tools](./Development-Guidelines#windows-development-tools)
* [General Tips](./Development-Guidelines#general-tips)
* [Database Conventions](./Development-Guidelines#database-conventions)

# [Architecture](./Architecture)
[Components:](./Architecture#components)
* [Database](./Architecture#database)
* [Collector](./Architecture#collector)
* [Config Genie](./Architecture#config-genie)
* [Checkmk Plugin](./Architecture#checkmk-plugin)
* [Extractor](./Architecture#extractor)

# [Installation](./Installation)
* [Prerequisites](./Installation#prerequisites)
* [Generate Key Pair](./Installation#generate-key-pair)
* [Deploy DBAid Database](./Installation#deploy-dbaid-database)
* [Deploy Config Genie](./Installation#deploy-config-genie)
* [Deploy Collector](./Installation#deploy-collector)
* [Deploy Checkmk](./Installation#deploy-checkmk)

# [Appendix](./Appendix)
* [Testing Checkmk](./Appendix#testing-checkmk)
* [Altering Default Parameters](./Appendix#altering-default-parameters)
* [DBAid Version Information](./Appendix#dbaid-version-information)
* [Ad Hoc Backups](./Appendix#ad-hoc-backups)

# [DBAid 6.x.x Documentation](./DBAid-6.x.x)
The basic architecture is the same for both older versions (6.3.0 and earlier) and current version but deployment is a little different.

[Components:](./DBAid-6.x.x#dbaid-6xx-components)
* [Database](./DBAid-6.x.x#dbaid-6xx-database)
* [Collector](./DBAid-6.x.x#dbaid-6xx-collector)
* [Config Genie](./DBAid-6.x.x#dbaid-6xx-config-genie)
* [Checkmk](./DBAid-6.x.x#dbaid-6xx-checkmk)
* [Extractor](./DBAid-6.x.x#dbaid-6xx-extractor)
* [Deprecated Components](./DBAid-6.x.x#dbaid-6xx-deprecated-components)

[Installation](./DBAid-6.x.x#dbaid-6xx-installation)
* [Prerequisites](./DBAid-6.x.x#dbaid-6xx-prerequisites)
* [Generate Key Pair](./DBAid-6.x.x#dbaid-6xx-generate-key-pair)
* [Deploy DBAid Database](./DBAid-6.x.x#dbaid-6xx-deploy-dbaid-database)
* [Deploy Config Genie](./DBAid-6.x.x#dbaid-6xx-deploy-config-genie)
* [Deploy Collector](./DBAid-6.x.x#dbaid-6xx-deploy-collector)
* [Deploy Check_MK](./DBAid-6.x.x#dbaid-6xx-deploy-check_mk)