#Models
##问题
* Project,Achievement 对应多个组织机构的设计
* Files 附件文件需要进一步细化设计
* Achievement 成果中软件著作权和技术相关设计
* 成果转化需要设计

##Legends
* @ : FK or id
* [...] w/ indent: Array of JSON
* { } : JSON type
* ? : Boolean type
* .. : Range type
* [ | ] : Enum type

##User
* AccountId
* Password
* IsDelete?
* Projects[...]

##Organization
* OrganizationId
* Name

##Project
* ProjectId
* ProjectName
* Members[...]
* Achievements[...]
* Activities[...]
* Files[...]
  - Tab
  - FilesName
  - FileUrl 

##Achievement
* AchievementId
* Type[PATENT|SOFTWARE_COPYRIGHT|TECHNOLOGY]
* Content
* @Project
* Patents[...]
* @Activity

##Activity
* ActivityId
* CreationTime
* @Project
* Title
* Members[...]
* Type[|]
* Status[START|END]
* Files[...]
  - Tab
  - FilesName
  - FileUrl 

##Patent
* PatentId
* Name
* Number
