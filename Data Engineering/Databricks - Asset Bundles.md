

- #### Databricks CLI

	- Documentation: https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/
	- Linux Instalation: https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install#curl-install

- Verify Databricks version - `databricks -v`
- ![](../attachments/Pasted%20image%2020261005163821.png)

- #### Authentication

	 -  Types
		- U2M ( User to Machine )
		- M2M ( Machine to Machine )
	
	- We need to get the Compute details , Example : Serverless SQL Warehouse 
	- ![](../attachments/Pasted%20image%2020261005181933.png)

	- Below command in CLI to connect to the Workspace / compute 
		`databricks auth login https://dbc-4ec3c........com 

- Providing the Profile name dev and 
```bash
Databricks CLI v0.278.0 found at /usr/local/bin/databricks
Your current $PATH prefers running CLI v0.18.0 at /home/userx/.local/bin/databricks

Because both are installed and available in $PATH, I assume you are trying to run the newer version.
If you want to disable this behavior you can set DATABRICKS_CLI_DO_NOT_EXECUTE_NEWER_VERSION=1.

Executing CLI v0.278.0...
-------------------------
Databricks profile name [DEFAULT]: dev
Gtk-Message: 18:21:56.198: Not loading module "atk-bridge": The functionality is provided by GTK natively. Please try to not load it.
Profile dev was successfully saved
userx@5u24j-en-PC:~$ 

```


- Databricks auth profiles 
```bash
userx@5u24j-en-PC:~/Desktop/Databricks/Asset_Bundles$ databricks auth profiles
Databricks CLI v0.278.0 found at /usr/local/bin/databricks
Your current $PATH prefers running CLI v0.18.0 at /home/userx/.local/bin/databricks

Because both are installed and available in $PATH, I assume you are trying to run the newer version.
If you want to disable this behavior you can set DATABRICKS_CLI_DO_NOT_EXECUTE_NEWER_VERSION=1.

Executing CLI v0.278.0...
-------------------------
Name     Host                                            Valid
DEFAULT  https://...............databricks.com  NO
dev      https://...............databricks.com  YES
userx@5u24j-en-PC:~/Desktop/Databricks/Asset_Bundles$ 
```

- Viewing Databricks Catalogs in my workspace

```bash
databricks catalogs list --profile dev
Databricks CLI v0.278.0 found at /usr/local/bin/databricks
Your current $PATH prefers running CLI v0.18.0 at /home/userx/.local/bin/databricks

Because both are installed and available in $PATH, I assume you are trying to run the newer version.
If you want to disable this behavior you can set DATABRICKS_CLI_DO_NOT_EXECUTE_NEWER_VERSION=1.

Executing CLI v0.278.0...
-------------------------
Name                  Type             Comment
datamodeling          MANAGED_CATALOG  
deltalake             MANAGED_CATALOG  
fmcg                  MANAGED_CATALOG  
integrated_workspace  MANAGED_CATALOG  
sdp_catalog           MANAGED_CATALOG  
uber                  MANAGED_CATALOG  
workspace             MANAGED_CATALOG  
samples               SYSTEM_CATALOG   These sample datasets are made available by third party data providers as well as open data sources. You can learn more about each data set by clicking on each one.

To discover more instantly available, free data sets across a wide range of industry use cases, visit [Databricks Marketplace](/marketplace).

Please note that the third party data sets represent a reduced portion of the available data attributes, volume, and data types available from providers, and are intended for educational rather than production purposes.
system  SYSTEM_CATALOG  System catalog (auto-created)
```

- Code to create new Catalog - `databricks catalogs create assetbundles --profile dev`  ( This wont work in databricks free edition )

- To get catalog details - `databricks catalogs get assetbundles --profile dev`
```bash
userx@5u24j-en-PC:~/Desktop/Databricks/Asset_Bundles$ databricks catalogs get assetbundles --profile dev
{
  "browse_only":false,
  "catalog_type":"MANAGED_CATALOG",
  "created_at":1791206066289,
  "created_by":"gmail.com",
  "effective_predictive_optimization_flag": {
    "inherited_from_name":"metastore_aws_us_east_2",
    "inherited_from_type":"METASTORE",
    "value":"ENABLE"
  },
  "enable_predictive_optimization":"INHERIT",
  "full_name":"assetbundles",
  "isolation_mode":"ISOLATED",
  "metastore_id":"7315eb1d-f9fa-45ff-8b2e-033be221038e",
  "name":"assetbundles",
  "owner":"gmail.com",
  "securable_type":"CATALOG",
  "storage_location":"s3://dbstorage-prod-ssw1w/uc/8a3515b8-bf97-4d4c-b84a-921b9af0942e/7315eb1d-f9fa-45ff-8b2e-033be221038e/__unitystorage/catalogs/df2d2248-4565-40ca-88d0-6469ae1d24af",
  "storage_root":"s3://dbstorage-prod-ssw1w/uc/8a3515b8-bf97-4d4c-b84a-921b9af0942e/7315eb1d-f9fa-45ff-8b2e-033be221038e",
  "updated_at":1791206068186,
  "updated_by":"gmail.com"
}
userx@5u24j-en-PC:~/Desktop/Databricks/Asset_Bundles$ 
```

- Creating Schema USING CLI - `databricks schemas create NAME CATALOG_NAME `  (NAME - name of the schema to be created)
```bash
userx@5u24j-en-PC:~/Desktop/Databricks/Asset_Bundles$ databricks schemas create bronze assetbundles --profile dev
{
  "browse_only":false,
  "catalog_name":"assetbundles",
  "catalog_type":"MANAGED_CATALOG",
  "created_at":1791206365324,
  "created_by":"gmail.com",
  "effective_predictive_optimization_flag": {
    "inherited_from_name":"metastore_aws_us_east_2",
    "inherited_from_type":"METASTORE",
    "value":"DISABLE"
  },
  "enable_predictive_optimization":"INHERIT",
  "full_name":"assetbundles.bronze",
  "metastore_id":"7315eb1d-f9fa-45ff-8b2e-033be221038e",
  "name":"bronze",
  "owner":"gmail.com",
  "schema_id":"ca63138a-1aec-41cb-b1c4-b06446347572",
  "updated_at":1791206365324,
  "updated_by":"gmail.com"
}
userx@5u24j-en-PC:~/Desktop/Databricks/Asset_Bundles$ 
```

## Databricks Asset Bundles 

- https://docs.databricks.com/aws/en/dev-tools/bundles/

- Declarative Automation Bundles (formerly known as Databricks Asset Bundles) are a tool to facilitate the adoption of software engineering best practices, including source control, code review, testing, and continuous integration and delivery (CI/CD), for your data and AI projects. Bundles provide a way to include metadata alongside your project's source files and make it possible to describe Databricks resources such as jobs and pipelines as source files. Ultimately a bundle is an end-to-end definition of a project, including how the project should be structured, tested, and deployed. This makes it easier to collaborate on projects during active development.

- Your bundle project's collection of source files and metadata is deployed as a single bundle to your target environment. A bundle includes the following parts:

	- Required cloud infrastructure and workspace configurations
	- Source files, such as notebooks and Python files, that include the business logic
	- Definitions and settings for Databricks resources, such as Lakeflow Jobs, Lakeflow pipelines, Dashboards, Model Serving endpoints, MLflow Experiments, and MLflow registered models
	- Unit tests and integration tests

- ![](../attachments/Pasted%20image%2020261005185406.png)

- #### Starting / Initializing a DAB - `databricks bundle init --profile NAME`
	- ` databricks bundle init --profile dev `

```bash
userx@5u24j-en-PC:~/Desktop/Databricks/Asset_Bundles$ databricks bundle init --profile dev
Welcome to the default Python template for Databricks Asset Bundles!

Answer the following questions to customize your project.
You can always change your configuration in the databricks.yml file later.

Note that https://dbc-4ec3cb51-0ee8.cloud.databricks.com is used for initialization.
(For information on how to change your profile, see https://docs.databricks.com/dev-tools/cli/profiles.html.)

Unique name for this project [my_project]: dabtutorial
Include a job that runs a notebook: yes
Include an ETL pipeline: yes
Include a sample Python package that builds into a wheel file: yes
Use serverless compute: yes
Default catalog for any tables created by this project [workspace]: assetbundles
Use a personal schema for each user working on this project.
(This is recommended. Your personal schema will be 'assetbundles.surajnair3840'.): no, I will customize the schema configuration later in databricks.yml

✨ Your new project has been created in the 'dabtutorial' directory!

To get started, refer to the project README.md file and the documentation at https://docs.databricks.com/dev-tools/bundles/index.html.
userx@5u24j-en-PC:~/Desktop/Databricks/Asset_Bundles$ 
```

- Folder created
- ![](../attachments/Pasted%20image%2020261005190639.png)

- We are in dabtutorial folder the actual Asset Bundle folder
- ![](../attachments/Pasted%20image%2020261005191047.png)

- ` .databricks `
	- ![](../attachments/Pasted%20image%2020261005191203.png)
	- This is the Transactional log folder , ( like delta_log in Delta lake and .git in git)

- We add a source code , Functionality code
- ![](../attachments/Pasted%20image%2020261007155240.png)
- Deploying Code
- ` databricks.yml ` is the deployment config file
- ![](../attachments/Pasted%20image%2020261007155512.png)

```yaml
# This is a Databricks asset bundle definition for dabtutorial.
# See https://docs.databricks.com/dev-tools/bundles/index.html for documentation.
bundle:
	name: dabtutorial
	uuid: 9c1aef7f---9c49-837814bacaf1

include:
- resources/*.yml
- resources/*/*.yml

# Variable declarations. These variables are assigned in the dev/prod targets below.

variables:
	catalog:
		description: The catalog to use
	schema:
		description: The schema to use

targets:
	dev:
		# The default target uses 'mode: development' to create a development copy.
		# - Deployed resources get prefixed with '[dev my_user_name]'
		# - Any job schedules and triggers are paused by default.
		# See also https://docs.databricks.com/dev-tools/bundles/deployment-modes.html.
	mode: development
	default: true
	workspace:
		host: https://dbc--0ee8.cloud.databricks.com
	variables:
		catalog: assetbundles
		schema: dev
	prod:
		mode: production
		workspace:
			host: https://dbc--0ee8.cloud.databricks.com
		# We explicitly deploy to /Workspace/Users/surajnair3840@gmail.com to make sure we only have a single copy.
			root_path: /Workspace/Users/@gmail.com/.bundle/${bundle.name}/${bundle.target}
	variables:
		catalog: assetbundles
		schema: prod
	permissions:
	- user_name: @gmail.com
		level: CAN_MANAGE
```

- ` targets `
	- Targets are used to different environment

- ` databricks bundle deploy --target dev `
	- Uploading to databricks workspace, deploying
```bash
userx@5u24j-en-PC:~/Desktop/Databricks/Asset_Bundles/dabtutorial$ databricks bundle deploy --target dev --profile dev
Uploading bundle files to /Workspace/Users/surajnair3840@gmail.com/.bundle/dabtutorial/dev/files...
Deploying resources...
Deployment complete!
userx@5u24j-en-PC:~/Desktop/Databricks/Asset_Bundles/dabtutorial$ 
```

- Once deployed ` .bundle ` folder is created
- ![](../attachments/Pasted%20image%2020261007162608.png)
- ![](../attachments/Pasted%20image%2020261007162620.png)
- ![](../attachments/Pasted%20image%2020261007162658.png)
- Empty folders will not get uploaded / deployed

- ### Deploying Jobs

	- Always recommended to use Databricks UI and then get the code once created
	- 