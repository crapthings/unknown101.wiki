#Models
##问题
* Project,Achievement 对应多个组织机构的设计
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
* @Organization
* profile{}
	- Name
	- Age
	- Gender
	- Education
	- Specialty
	- Avatar
	- Introduce	

##Organization
* OrganizationId
* Name
* parent
* child

##Project
* ProjectId
* ProjectName
* Members[...]
* Achievements[...]
* Activities[...]
* Files[...]

##Achievement
* AchievementId
* Type[PATENT|SOFTWARE_COPYRIGHT|TECHNOLOGY]
* Content
* @Project
* Patents[...]
* @Activity
* Files[...]

##Activity
* ActivityId
* CreationTime
* @Project
* Title
* Content
* Members[...]
* Type[PATENT|...]
* Status[START|END]

##Patent
* PatentId
* @Project
* Name
* Number
* Files[...]

##File
* FileId
* FileName
* FileUrl
* @Project
* @Patent
* @Achievement
* UpdateTime
