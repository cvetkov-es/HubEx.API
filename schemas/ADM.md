# ADM — схемы

> **Что здесь:** определения типов запросов/ответов сервиса ADM. Ручки, ссылающиеся на них — `endpoints/ADM.md`.

```
type AccountResult { ban?: BanResult, email?: str /* Адрес эл.почты, используемый для входа в систему */, id?: int /* Идентификатор */, login?: str /* Логин, используемый для входа в систему */, mobilePhone?: str /* Номер телефона, используемый для входа в систему */ }
type ActualLocationResult { actuality?: datetime /* Актуальность */, coordinate?: str /* Координаты */, timeZone?: IdNameResultOfShortNullable }
type ADDONPAddData { addonID?: str, addonUrl?: str, iconUrl?: str, isMobile?: bool, name: str, resourceID?: int, version?: str }
type ADDONPUpdateData { addonID?: str, name: str, version?: str }
type AddTenantPackageData { addonID?: str, isMobile?: bool, version?: str }
type ADMCActionDataOfShort { data: int[], userTemplateID: int }
type ADMIAddData { allowRegisterWithoutVerification: bool, allowSelfRegistration: bool, description?: str, isForSupport: bool, isPublic: bool, pinCode?: str, requiredSelfRegistration?: bool, userTemplateID?: int, validFrom: datetime, validTill: datetime }
type ADMIUpdateData { allowRegisterWithoutVerification: bool, allowSelfRegistration: bool, description?: str, id: uuid, isForSupport: bool, isPublic: bool, pinCode?: str, requiredSelfRegistration?: bool, userTemplateID?: int, validFrom: datetime, validTill: datetime }
type ADMPUAddData { allowReadonlyOnly: bool, code: str, description?: str, mustBeAssignedToRole: bool }
type ADMPUUpdateData { allowReadonlyOnly: bool, code: str, description?: str, id: int, mustBeAssignedToRole: bool }
type ADMRAAddData { attachmentID?: int, roleID?: int }
type ADMRAddData { description?: str, name: str }
type ADMRADeleteData { attachmentID?: int, roleID?: int }
type ADMRCopyData { copiedRoleID: int, description?: str, name: str }
type ADMRPAAddData { data: int[], roleID: int }
type ADMRPAddData { isEnabled?: bool, packageID: str, packageVersion: str }
type ADMRPADeleteData { data: int[], roleID: int }
type ADMRPEAddData { data: int[], roleID: int }
type ADMRPEDeleteData { data: int[], roleID: int }
type ADMRPUAddData { capabilityID: int, data: int[], roleID: int }
type ADMRPUDeleteData { capabilityID: int, data: int[], roleID: int }
type ADMRTLQAddData { data: int[], roleID?: int }
type ADMRTLQDeleteData { data: int[], roleID?: int }
type ADMRUpdateData { description?: str, id: int, name: str }
type ADMTCRAddData { accountID: int, companiesCount?: int, licenseID?: int, ownerFirstName?: str, ownerLastName?: str, ownerMiddleName?: str, publicTaskTemplatesCount?: int, techniciansCount?: int, templateID?: int, tenantFullName?: str, tenantName: str, tenantUriName: str }
type ADMTLAddData { dateFrom: datetime, dateTill: datetime, licenseID: int, paymentInfo: PaymentData, quantity?: int }
type ADMTLUpdateData { dateFrom: datetime, dateTill: datetime, id: int, licenseID: int, quantity?: int }
type ADMTMAddData { accountID: int, description?: str, invitationID?: uuid, userID: int, validTill: datetime }
type ADMTMUpdateData { description?: str, id?: int, validTill: datetime }
type ADMTVAddData { description?: str, name: str, value: str }
type ADMTVUpdateData { description?: str, name: str, value: str }
type ADMUAAttributeData { attributeID: int, sortOrder: int, value: str }
type ADMUAddData { accountDomainLogin: str, banReasonID?: int, banTill?: datetime, email: str, firstName: str, geotrackingModeID?: int, isCustomer: bool, isEmailVerified: bool, isMobilePhoneVerified: bool, isTeam: bool, isTechnician: bool, lastName: str, middleName?: str, mobilePhone: str, mobilityID?: int, otherPhone?: str, rate?: float, rateCurrencyID?: int, sexID?: int, userTypeID?: int, verificationCodeHash?: str, workPhone?: str }
type ADMUALQAddData { data: int[], userID?: int }
type ADMUALQDeleteData { data: int[], userID?: int }
type ADMUCLQAddData { data: int[], userID?: int }
type ADMUCLQDeleteData { data: int[], userID?: int }
type ADMUDAddData { districtID: int, scheduleRuleID?: int }
type ADMUDNMergeData { isOn?: bool, providerID?: int }
type ADMUDUpdateData { districtID: int, scheduleRuleID?: int }
type ADMUserTemplateAddData { banReasonID?: int, banTill?: datetime, defaultLocationID?: int, description?: str, geoTrackingModeID?: int, isCustomer?: bool, isTeam?: bool, isTechnician?: bool, mobilityID?: int, name: str, userTypeID?: int }
type ADMUTLQAddData { data: int[], userID?: int }
type ADMUTLQDeleteData { data: int[], userID?: int }
type ADMUTUpdateData { banReasonID?: int, banTill?: datetime, defaultLocationID?: int, description?: str, geoTrackingModeID?: int, id: int, isCustomer?: bool, isTeam?: bool, isTechnician?: bool, mobilityID?: int, name: str, userTypeID?: int }
type ADMUUpdateData { accountDomainLogin: str, banReasonID?: int, banTill?: datetime, email: str, firstName: str, geotrackingModeID?: int, isCustomer: bool, isDelegationOn: bool, isEmailVerified: bool, isMobilePhoneVerified: bool, isTeam: bool, isTechnician: bool, lastName: str, middleName?: str, mobilePhone: str, mobilityID?: int, otherPhone?: str, rate?: float, rateCurrencyID?: int, sexID?: int, userTypeID?: int, verificationCodeHash?: str, workPhone?: str }
type AllowedPageResult { code?: str, nameRu?: str, resourceID?: int, resourceNameRu?: str, tenantID?: int, version?: str }
type ApiBaseData { data: int[], roleID: int }
type AssetAssignmentResult { asset?: AssetResult, notes?: str /* Примечания */, validityPeriod?: PeriodResult }
type AssetFlagFilter { hasSchema?: bool, isAssigned?: bool, isMobile?: bool }
type AssetListQueryResult { filter?: ESAAssetFilterData, name?: str /* Название */, queryString?: str /* Query-сегмент Uri-строка запроса списка заявок по сохраненному фильтру */, range?: DARangeData, searchText?: str /* Текст поиска */, sort?: DASortData }
type AssetResult { deleted?: datetime, host?: IdNameDeletedResultOfInt, id?: int, name?: str, parentID?: int }
type AssetTextFilter { name?: str }
type AttributeTypeResult { code?: str /* Код типа атрибута */, id?: int, name?: str }
type BanResult { banReason?: IdNameDescriptionResultOfByteNullable, dateTill?: datetime /* Срок действия бана */ }
type CompanyFilterData { assetClasses?: int[], assetTypes?: int[], assets?: int[], attributeValues?: JToken, attributes?: int[], checkLists?: int[], companies?: int[], companyFlags?: CompanyFlagFilter, companyRegistrationTypes?: int[], contacts?: int[], contracts?: int[], creationPeriod?: PeriodResult, criticalities?: int[], dateRangePeriod?: PeriodResult, districts?: int[], erpIDs?: str[], eventTransportTypes?: int[], exportFlags?: ExportFlagFilter, flags?: FlagFilter, geoViewPort?: LocationFilter, materials?: int[], modifiedPeriod?: PeriodResult, orgUnits?: int[], parents?: int[], scheduleRules?: int[], skills?: int[], startWithAssets?: int[], systemTags?: int[], tags?: str[], taskTypes?: int[], tasks?: int[], users?: int[], validityOnDates?: datetime[], validityPeriod?: PeriodResult, warehouses?: int[], workTypes?: int[] }
type CompanyFlagFilter { isContractorHolder?: bool, isEmployer?: bool, isOurCompany?: bool, isVATTaxpayer?: bool }
type CompanyListQueryResult { filter?: CompanyFilterData, name?: str /* Название */, queryString?: str /* Query-сегмент Uri-cтрока запроса списка компаний по сохраненному фильтру */, range?: DARangeData, searchText?: str /* Текст поиска */, sort?: DASortData }
type Coordinate { latitude?: float, longitude?: float }
type CoordinateAccuracy { id?: int /* Идентификатор настройки */, isDefault?: bool /* Признак дефолтности настройки */, parametersJson?: str /* Настройки в виде JSON-строки */ }
type CurrencyResult { asciiCode?: str /* ASCII код валюты */, id?: int /* Идентификатор */, shortName?: str /* Краткое название */ }
type DARangeData { fetch?: int, offset?: int }
type DASortData { direction?: SortDirection, orderBy?: int }
type DefaultLocationResult { address?: str /* Адрес */, coordinate?: str /* Координаты */, description?: str /* Описание локации */, id?: int /* Идентификатор локации */, timeZone?: IdNameResultOfShortNullable }
type DetailedInfoResult { accountDomainLogin?: str /* Доменный логин аккаунта пользователя */, actualLocation?: ActualLocationResult, avatarUrl?: str /* Url-к аватарке пользователя */, ban?: BanResult, defaultLocation?: DefaultLocationResult, email?: str /* Адрес электронной почты */, firstName?: str /* Имя */, flags?: map<bool> /* Флаги пользователя */, geoTrackingMode?: IdNameResultOfByte, isCustomer?: bool /* Признак клиента */, isEmailVerified?: bool /* Признак верифицированного адреса электронной почты */, isMobilePhoneVerified?: bool /* Признак верифицированного номера мобильного телефона */, isTeam?: bool /* Признак бригады */, isTechnician?: bool /* Признак полевого инженера */, lastName?: str /* Фамилия */, lastSeen?: datetime /* Метка времени последнего запроса на API */, middleName?: str /* Отчество */, mobilePhone?: str /* Номер мобильного телефона */, mobility?: IdNameResultOfByte, otherPhone?: str /* Прочий номер телефона */, rate?: float /* Ставка сотрудника в час */, rateCurrency?: CurrencyResult, rating?: RatingResult, sex?: IdNameResultOfByte, teamLeader?: TeamLeaderResult, teamUserID?: int /* Идентификатор пользователя, как бригады */, workPhone?: str /* Номер рабочего телефона */ }
type DomainResult { code?: str, id?: int /* Внутренний идентификатор домена */, name?: str /* Описание для UI домена */ }
type DUDNPostData { data: ADMUDNMergeData[] /* Набор данных уведомлений */, userID: int /* Идентификатор пользователя */ }
type DURDeleteData { roleIDs: int[] /* Набор идентификаторов ролей */, userID: int /* Идентификатор пользователя */ }
type DURegisterData { accountDomainLogin?: str /* Логин домена аккаунта пользователя */, email?: str /* Адрес электронной почты */, firstName: str /* Имя */, invitationID: uuid /* Идентификатор приглашения */, lastName: str /* Фамилия */, middleName?: str /* Отчество */, mobilePhone?: str /* Номер мобильного телефона */ }
type DURPostData { roleIDs: int[] /* Набор идентификаторов ролей */, userID: int /* Идентификатор пользователя */ }
type DUTDeleteData { tags: str[] /* Набор тегов */, userID: int /* Идентификатор пользователя */ }
type DUTPostData { tags: str[] /* Набор тегов */, userID: int /* Идентификатор пользователя */ }
type EmploymentResult { company?: IdNameResultOfShort, orgUnit?: OrgUnitResult, position?: str /* Название должности */, scheduleRuleID?: int /* Идентификатор правила графика рабочего времени */ }
type EmploymentShortResult { company?: str /* Название компании */, position?: str /* Название должности */, scheduleRuleID?: int /* Идентификатор правила графика рабочего времени */ }
type EmploymentUserProfileResult { company?: IdNameResultOfShort, dateFrom?: datetime /* Дата начала периода */, dateTill?: datetime /* Дата окончания периода */, orgUnit?: OrgUnitResult, position?: str /* Название должности */, scheduleRuleID?: int /* Идентификатор правила графика рабочего времени */ }
type ErrorModel { arguments?: map<str>, code?: str, message?: str, traceIdentifier?: str }
type ESAAssetFilterData { assetClasses?: int[], assetFlags?: AssetFlagFilter, assetText?: AssetTextFilter, assetTypes?: int[], assets?: int[], attributeValues?: JToken, attributes?: int[], checkLists?: int[], companies?: int[], companyRegistrationTypes?: int[], contacts?: int[], contracts?: int[], creationPeriod?: PeriodResult, criticalities?: int[], dateRangePeriod?: PeriodResult, districts?: int[], erpIDs?: str[], eventTransportTypes?: int[], exportFlags?: ExportFlagFilter, flags?: FlagFilter, geoViewPort?: LocationFilter, materials?: int[], modifiedPeriod?: PeriodResult, orgUnits?: int[], parents?: int[], responsiblePersons?: int[], scheduleRules?: int[], skills?: int[], startWithAssets?: int[], systemTags?: int[], tags?: str[], taskTypes?: int[], tasks?: int[], users?: int[], validityOnDates?: datetime[], validityPeriod?: PeriodResult, warehouses?: int[], warrantyPeriod?: PeriodResult, workTypes?: int[] }
type ExportFlagFilter { noData?: bool }
type FlagFilter { isDeleted?: bool, isExternal?: bool, isHidden?: bool, isPublic?: bool, isPublished?: bool, isRead?: bool, isSystem?: bool }
type FromBodyUploadData { checkSum?: str, contentLength?: int, contentStream?: file, contentType: str, coordinate?: str, description?: str, file: str, fileName: str, isIgnorePossibleDuplication?: bool, isPublic?: bool, md5Hash?: str, roles?: int[], uid?: uuid }
type GetShortResult { allowRegisterWithoutVerification?: bool /* Признак разрешения регистрации без верификации */, allowSelfRegistration?: bool /* Флаг, указывающий на разрешение саморегистрации по данному приглашению */, description?: str /* Описание */, id?: uuid /* Идентификатор приглашения */, isPublic?: bool /* Флаг публичности приглашения */, requiredSelfRegistration?: bool /* Флаг, указывающий на обязательную саморегистрацию по данному приглашению */, tenant?: RTListResult, validFrom?: datetime /* Начало периода действия приглашения */, validTill?: datetime /* Окончание периода действия приглашения */ }
type IdCodeNameResultOfInt { code?: str, id?: int, name?: str }
type IdNameDeletedResultOfInt { deleted?: datetime, id?: int, name?: str }
type IdNameDescriptionEntityOfByte { descriptionRu?: str, id?: int, nameRu?: str }
type IdNameDescriptionResultOfByteNullable { description?: str, id?: int, name?: str }
type IdNameDescriptionResultOfShort { description?: str, id?: int, name?: str }
type IdNameErpIDResultOfShort { erpID?: str, id?: int, name?: str }
type IdNameResultOfByte { id?: int, name?: str }
type IdNameResultOfInt { id?: int, name?: str }
type IdNameResultOfShort { id?: int, name?: str }
type IdNameResultOfShortNullable { id?: int, name?: str }
type ITenantEntity { banReasonID?: int, banTill?: datetime, created?: datetime, deleted?: datetime, deletedBy?: int, fullName?: str, id?: int, isTemplate?: bool, modified?: datetime, modifiedBy?: int, name?: str, powerTenantMemberID?: int, uriName?: str }
type JToken JToken[]
type LicenseResult { code?: str /* Код лицензии */, description?: str, id?: int, name?: str }
type ListDistrictResult { name?: str /* Название участка */, parentID?: int /* Идентификатор родительского участка */ }
type ListTenantLicenseResult { dateFrom?: datetime /* Действие лицензии с */, dateTill?: datetime /* Действие лицензии до */, license?: LicenseResult, remainig?: TotalCountTenantLicenseResult, status?: IdNameResultOfByte, total?: TotalCountTenantLicenseResult, trialPeriodDays?: int /* Количество дней триального периода */, type?: IdNameResultOfByte }
type LocationFilter { pointCenter?: Coordinate, pointNorthEast?: Coordinate, pointSouthWest?: Coordinate, radius?: float }
type MarkRatingResult { countOfTotal?: float /* Количество текущей оценки от общего количества оценок */, direction?: int /* Показатель роста оценки */, markNumber?: int /* Оценка по рейтингу */ }
type OperationDataOfADMUDAddData { data: ADMUDAddData[] /* Данные непосредственно участка */, userID: int /* Идентификатор пользователя */ }
type OperationDataOfADMUDUpdateData { data: ADMUDUpdateData[] /* Данные непосредственно участка */, userID: int /* Идентификатор пользователя */ }
type OperationDataOfShort { data: int[] /* Данные непосредственно участка */, userID: int /* Идентификатор пользователя */ }
type OrgUnitResult { id?: int, name?: str, parentID?: int /* Идентификатор родительского подразделения */ }
type PackageIdentifier { addonID?: str, version?: str }
type PackageResult { iconUrl?: str /* URL-адрес изображения для иконки */, id?: str, isAddAuthorizeParameters?: bool, name?: str, version?: str /* Версия расширения */ }
type PaymentData { bankName: str, bic: str, checkingAccount: str, contactPerson: str, correspondingAccount: str, email?: str, iec: str, lawAddress: str, payer: str, phone?: str, postAddress: str, tin: str }
type PaymentResult { bankName?: str /* Банк */, bic?: str /* БИК (Банковский Идентификационный Код) */, checkingAccount?: str /* Расчётный счёт */, contactPerson?: str /* Контактное лицо */, correspondingAccount?: str /* Корреспондентский счёт */, email?: str /* Email */, iec?: str /* КПП (Код Постановки на Учет) */, lawAddress?: str /* Юридический адрес */, payer?: str /* Плательщик */, phone?: str /* Телефон */, postAddress?: str /* Почтовый адрес */, tin?: str /* ИНН (Идентификационный Номер Налогоплательщика) */ }
type PeriodResult { from?: datetime, till?: datetime }
type ProviderResult { code?: str /* Код провайдера */, id?: int /* Идентификатор провайдера */, isAvailableForUser?: bool /* Флаг применимости провайдера для пользователя */, isOn?: bool /* Флаг включения */, name?: str /* Наименование провайдера */ }
type RatingListResult { averageRating?: float /* Среднее значение по критерию рейтинга */, id?: int /* ID критерия рейтинга */, name?: str /* Название критерия рейтинга */, rating?: MarkRatingResult[] /* Данные по рейтингу */ }
type RatingResult { timestamp?: datetime /* Метка времени рейтинга */, total?: float /* Общий рейтинг */, totalTrendDirection?: float /* Направление тренда рейтинга */ }
type RatingTechnicianResult { averageRating?: float /* Средний общий рейтинг инженера */, maxMark?: int /* Максимально возможная оценка рейтинга */, ratingCriterias?: RatingListResult[] /* Данные по критериям рейтинга */, technicianID?: int /* ID инженера */ }
type RBRListResult { code?: str /* Код */, description?: str /* Описание */, name?: str /* Название */ }
type RCAttachmentResult { contentType?: str /* MIME-тип вложенного файла */, description?: str /* Описание */, fileName?: str /* Название файла (с расширением) */, isUploaded?: bool, publicUrl?: str /* Публичная ссылка на файл (только для опубликованных файлов) */ }
type RCListResult { code?: str /* Код возможности */, name?: str /* Название */, weightCoefficient?: int /* Весовой коэффициент */ }
type RegistrationVerifyData { accountID: int /* Идентификатор учетной записи */, tenantID: int /* Идентификатор тенанта */ }
type RejectData { id: str, reason: str }
type RIAddResult { id?: uuid /* Идентификатор приглашения */, tenantID?: int /* Идентификатор тенанта */ }
type RIGetResult { allowRegisterWithoutVerification?: bool /* Признак разрешения регистрации без верификации */, allowSelfRegistration?: bool /* Флаг, указывающий на разрешение саморегистрации по данному приглашению */, description?: str /* Описание */, id?: uuid /* Идентификатор приглашения */, isForSupport?: bool /* Флаг, указывающий на предназначение приглашения для поддержки */, isPublic?: bool /* Флаг публичности приглашения */, pinCode?: str /* Пин-код */, requiredSelfRegistration?: bool /* Флаг, указывающий на обязательную саморегистрацию по данному приглашению */, tenant?: RTListResult, userTemplate?: IdNameDescriptionResultOfShort, validFrom?: datetime /* Начало периода действия приглашения */, validTill?: datetime /* Окончание периода действия приглашения */ }
type RoleTaskAttributeDto { attributeID?: int, isAccessable?: bool, roleID?: int }
type RoleTaskAttributeSettings { attributeID?: int /* Идентификатор атрибута */, isAccessable?: bool /* Признак доступности атрибута для роли */, isDefault?: bool /* Признак наличия кастомной записи по доступности атрибута для роли */, roleID?: int /* Идентификатор роли */ }
type RPAListResult { code?: str /* Код полномочия */, description?: str /* Описание полномочия */ }
type RPATListResult { code?: str /* Код полномочия */, description?: str /* Описание полномочия */, id?: int, name?: str, permissionApiID?: int /* Идентификатор полномочия */ }
type RPEListResult { code?: str /* Код полномочия */, description?: str /* Описание полномочия */ }
type RPETListResult { code?: str /* Код полномочия */, description?: str /* Описание полномочия */, id?: int, name?: str, permissionExtID?: int /* Идентификатор полномочия */ }
type RPUGetResult { allowReadonlyOnly?: bool /* Флаг "только для чтения" */, allowRewritableOnly?: bool /* Флаг разрешения полномочия только для чтения и записи */, code?: str /* Код полномочия */, deleted?: datetime /* Дата удаления UI полномочия (null, если не удалено) */, description?: str /* Описание полномочия */, isSystem?: bool /* Флаг системного полномочия */, mustBeAssignedToRole?: bool /* Флаг ассоциации полномочия с ролью */ }
type RPUTListResult { allowReadonlyOnly?: bool /* Флаг "только для чтения" */, allowRewritableOnly?: bool /* Флаг разрешения полномочия только для чтения и записи */, code?: str /* Код полномочия */, description?: str /* Описание полномочия */, id?: int, mustBeAssignedToRole?: bool /* Флаг ассоциации полномочия с ролью */, name?: str, permissionUiID?: int /* Идентификатор полномочия */ }
type RRAListResult { applicationCode?: str /* Код приложения */, applicationName?: str /* Название приложения */ }
type RRAMergeResult { applicationID?: int /* ID приложения */, roleID?: int /* ID роли */, tenantID?: int /* ID тенанта */ }
type RRAPostResult { attachmentID?: int /* Идентификатор вложенного файла */, roleID?: int /* Идентификатор роли */ }
type RRGetResult { deleted?: datetime /* Дата удаления роли (null, если не удалено) */, description?: str /* Описание роли */, id?: int /* Идентификатор роли */, name?: str /* Имя роли */, systemRoles?: IdNameResultOfShort[] /* Системные роли */ }
type RRPAListResult { code?: str /* Код связанного с ролью API-полномочия */, description?: str /* Описание связанного с ролью API-полномочия */, isChecked?: bool /* Флаг что полномочие выбрано у роли */, permissionApiID?: int /* Идентификатор API полномочия пользователя */, systemTag?: IdNameResultOfByte }
type RRPAPostResult { permissionApiID?: int /* Идентификатор связанного с ней API-полномочия */, roleID?: int /* Идентификатор роли */ }
type RRPEListResult { code?: str /* Код связанного с ролью EXT-полномочия */, description?: str /* Описание связанного с ролью EXT-полномочия */, isChecked?: bool /* Флаг что полномочие выбрано у роли */, permissionExtID?: int /* Идентификатор расширенного полномочия пользователя */, systemTag?: IdNameResultOfByte }
type RRPEPostResult { permissionExtID?: int /* Идентификатор связанного с ней Ext-полномочия */, roleID?: int /* Идентификатор роли */ }
type RRPListResult { isEnabled?: bool /* Флаг что расширение включено у роли */, packageID?: str /* Идентификатор связанного с ролью расширения */, packageName?: str /* Наименование расширения */, packageVersion?: str /* Версия связанного с ролью расширения */, resource?: IdCodeNameResultOfInt }
type RRPPostResult { id?: int /* Идентификатор расширения роли */, packageID?: str /* Идентификатор расширения */, packageVersion?: str /* Версия расширения */, roleID?: int /* Идентификатор роли */ }
type RRPUListResult { allowReadonlyOnly?: bool /* Флаг разрешения полномочия только для чтения */, allowRewritableOnly?: bool /* Флаг разрешения полномочия только для чтения и записи */, capabilityID?: int /* Идентификатор возможности для UI-полномочия роли */, code?: str /* Код связанного с ролью UI-полномочия */, description?: str /* Описание связанного с ролью UI-полномочия */, isChecked?: bool /* Флаг что полномочие выбрано у роли */, isSystem?: bool /* Флаг системного полномочия */, mustBeAssignedToRole?: bool /* Флаг обязательности связи с ролью */, permissionUiID?: int /* Идентификатор UI полномочия пользователя */, systemTag?: IdNameResultOfByte }
type RRPUPostResult { permissionUiID?: int /* Идентификатор связанного с ней UI-полномочия */, roleID?: int /* Идентификатор роли */ }
type RRTLQPostResult { roleID?: int /* Идентификатор роли */, taskListQueryID?: int /* Идентификатор сохраненного запроса */ }
type RTCRGetResult { approved?: datetime /* Метка времени, когда запрос был утвержден */, created?: datetime /* Метка времени, когда запрос был создан */, id?: str, processed?: datetime /* Метка времени, когда запрос был обработан */, rejected?: datetime /* Метка времени, когда запрос был отклонен */, rejectionReason?: str /* Причина отклонения запроса */, tenant?: IdNameResultOfShort }
type RTCRPostResult { id?: str /* Идентификатор только что созданного запроса */ }
type RTGetResult { fullName?: str /* Полное название тенанта */, id?: int, name?: str, owner?: TenantOwnerResult, paymentInfo?: PaymentResult, uriName?: str /* Uri тенанта */ }
type RTListResult { banned?: BanResult, fullName?: str /* Полное название тенанта */, id?: int, isCurrent?: bool /* Является ли тенант текущим для пользователя */, name?: str, owner?: TenantMemberResult, tenantMembers?: TenantMemberResult[] /* Учетные записи в тенанте */, uriName?: str /* Uri тенанта */ }
type RTMGetResult { accountID?: int /* Идентификатор учетной записи */, description?: str /* Описание */, id?: int /* Идентификатор члена тенанта */, userID?: int /* Идентификатор пользователя */, validTill?: datetime /* Срок действия */ }
type RTMListResult { account?: AccountResult, description?: str /* Описание */, id?: int /* Идентификатор члена тенанта */, tokens?: TenantMemberTokensResult, user?: RTMUserResult, validTill?: datetime /* Срок действия */ }
type RTMUserResult { ban?: BanResult, firstName?: str /* Имя */, id?: int /* Идентификатор пользователя */, lastName?: str /* Фамилия */, middleName?: str /* Отчество */ }
type RTPListResult { package?: PackageResult, resource?: IdNameResultOfInt }
type RTSGetResult { defaultCurrency?: CurrencyResult, defaultMailBoxID?: int /* Идентификатор почты по умолчанию */, defaultTimezoneID?: int /* Идентификатор часового пояса тенанта */, geoDataRetentionMonths?: int /* Срок хранения геоданных пользователя в месяцах */, managerEmail?: str /* Email менеджера тенанта */, managerFullName?: str /* ФИО менеджера тенанта */, managerPhone?: str /* Телефон менеджера тенанта */, realm?: str /* Realm тенанта */, storageApiUrl?: str /* URL API хранилища файлов */, storageProviderID?: int /* Идентификатор типа хранилища */, storageUrl?: str /* URL хранилища файлов */, supportEmail?: str /* Адрес электронной почты поддержки тенанта */, supportPhone?: str /* Номер телефона поддержки тенанта */ }
type RTVListResult { description?: str /* Описание переменной окружения тенанта */, value?: str /* Значение переменной окружения тенанта */ }
type RUALQPostResult { assetListQueryID?: int /* Идентификатор сохраненного запроса */, userID?: int /* Идентификатор пользователя */ }
type RUCLQPostResult { companyListQueryID?: int /* Идентификатор сохраненного запроса */, userID?: int /* Идентификатор пользователя */ }
type RUDNListResult { email?: str /* Адрес электронной почты */, mobilePhone?: str /* Номер мобильного телефона */, providers?: ProviderResult[] /* Провайдеры уведомлений */ }
type RUDNMergeResult { isOn?: bool /* Флаг включения */, providerID?: int /* Идентификатор провайдера */ }
type RUDPGetResult { mobilePage?: str /* Строка стартовой страницы для МП */, mobilePageNameRu?: str /* Название стартовой страницы МП на русском (из БД, `DefaultPageMobileNameRu`) */, tenantID?: int /* Идентификатор тенанта */, userID?: int /* Идентификатор пользователя */, webPage?: str /* Строка стартовой страницы для Web */, webPageNameRu?: str /* Название web-стартовой страницы на русском (из БД, `DefaultPageWebNameRu`) */ }
type RUOBListResult { code?: str /* Код способа сортировки заявок */, name?: str /* Название способа сортировки заявок */ }
type RUTAddResult { tag?: str /* Тег */, userID?: int /* Идентификатор пользователя */ }
type RUTGetResult { banned?: BanResult, defaultLocation?: DefaultLocationResult, description?: str /* Описание шаблона */, geoTrackingMode?: IdNameResultOfByte, id?: int /* Идентификатор шаблона пользователя */, isCustomer?: bool /* Признак клиента */, isTeam?: bool /* Признак бригады */, isTechnician?: bool /* Признак полевого инженера */, mobility?: IdNameResultOfByte, name?: str /* Наименование шаблона */ }
type RUTListResult { banned?: BanResult, defaultLocationID?: int /* Идентификатор локации по умолчанию */, description?: str /* Описание шаблона */, districts?: IdNameResultOfShort[] /* Список участков, назначенных шаблонному пользователю */, geoTrackingModeID?: int /* Идентификатор режима отслеживания геопозиции */, id?: int /* Идентификатор шаблона пользователя */, isCustomer?: bool /* Признак клиента */, isTeam?: bool /* Признак бригады */, isTechnician?: bool /* Признак полевого инженера */, mobilityID?: int /* Идентификатор типа мобильности */, name?: str /* Наименование шаблона */, roles?: IdNameResultOfShort[] /* Список ролей, назначенных шаблонному пользователю */ }
type RUTLQPostResult { taskListQueryID?: int /* Идентификатор сохраненного запроса */, userID?: int /* Идентификатор пользователя */ }
type RUUserResult { avatarUrl?: str /* Url-к аватарке пользователя */, banTill?: datetime /* Срок блокировки пользователя */, coordinate?: str /* Актуальная координата сотрудника */, deleted?: datetime /* Метка времени удаления пользователя (UTC) */, districts?: IdNameResultOfShort[] /* Список участков пользователя (без иерархии) */, email?: str /* Адрес электронной почты */, employments?: EmploymentResult[] /* Занятость сотрудника */, firstName?: str /* Имя */, isCustomer?: bool /* Признак клиента */, isEmailVerified?: bool /* Признак верифицированного адреса электронной почты */, isMobilePhoneVerified?: bool /* Признак верифицированного номера мобильного телефона */, isTeam?: bool /* Признак бригады */, isTechnician?: bool /* Признак полевого инженера */, lastName?: str /* Фамилия */, lastSeen?: datetime /* Метка времени последнего запроса на API */, locationActuality?: datetime /* Актуальность координаты */, middleName?: str /* Отчество */, mobilePhone?: str /* Номер мобильного телефона */, otherPhone?: str /* Прочий номер телефона */, rate?: float /* Ставка сотрудника в час */, rateCurrency?: CurrencyResult, relevance?: UserRelevance, sortOrder?: int /* Индекс сортировки */, taskActualities?: map<UserTaskActualityResult> /* Актуальности заявок, назначенных на сотрудников */, totalRating?: float /* Рейтинг сотрудника */, userID?: int /* Идентификатор пользователя */, workPhone?: str /* Номер рабочего телефона */ }
type SelfRegisterResult { accountID?: int /* Идентификатор учетной записи */, tenantID?: int /* Идентификатор тенанта */, userID?: int /* Идентификатор пользователя */, verificationCodeRepeatTimeout?: int /* Время в секундах по таймауту для повторной отправки верификационного сообщения */ }
type ServiceUserResult { tenantMemberID?: int /* Идентификатор члена тенанта */, userID?: int /* Идентификатор пользователя */ }
type SkillResult { dateFrom?: datetime /* Дата начала действия навыка */, dateTill?: datetime /* Дата окончания действия навыка */, id?: int, name?: str }
type SortDirection enum(Ascending, Descending)
type TaskFilterData { approvalWith?: int[], assetClasses?: int[], assetResponsiblePersons?: int[], assetSchemas?: int[], assetTypes?: int[], assets?: int[], assignationPeriod?: PeriodResult, assignedTo?: int[], attributeValues?: JToken, attributes?: int[], branches?: int[], checkLists?: int[], closingPeriod?: PeriodResult, companies?: int[], companyRegistrationTypes?: int[], completedWorks?: int[], completionPeriod?: PeriodResult, contacts?: int[], contracts?: int[], creationPeriod?: PeriodResult, criticalities?: int[], dateRangePeriod?: PeriodResult, deadlinePeriod?: PeriodResult, districts?: int[], erpIDs?: str[], escalatedTo?: int[], eventTransportTypes?: int[], exportFlags?: ExportFlagFilter, flags?: FlagFilter, geoViewPort?: LocationFilter, lastModifiedPeriod?: PeriodResult, materials?: int[], modifiedPeriod?: PeriodResult, orgUnits?: int[], parents?: int[], payeeCompanies?: int[], ratingCriterias?: int[], requestMethods?: int[], requestedBy?: int[], scheduleRules?: int[], sections?: str[], skills?: int[], startWithAssets?: int[], systemTags?: int[], tabs?: str[], tags?: str[], taskFlags?: TaskFlagFilter, taskNumbers?: str[], taskStages?: int[], taskStatuses?: int[], taskTemplates?: str[], taskTypes?: int[], tasks?: int[], users?: int[], validityOnDates?: datetime[], validityPeriod?: PeriodResult, warehouses?: int[], workTypes?: int[] }
type TaskFlagFilter { hasAssigneeCheckedIn?: bool, isAssigned?: bool, isClosed?: bool, isCompleted?: bool, isFavourite?: bool, isOutdated?: bool, isRated?: bool, isScheduled?: bool, topLevelTasksForHierarchy?: bool }
type TaskListQueryResult { filter?: TaskFilterData, isUserQuery?: bool, name?: str /* Название */, queryString?: str /* Query-сегмент Uri-строка запроса списка заявок по сохраненному фильтру */, range?: DARangeData, searchText?: str /* Текст поиска */, sort?: DASortData }
type TeamLeaderResult { leadFirstName?: str /* Имя бригадира */, leadID?: int /* Идентификатор бригадира */, leadLastName?: str /* Фамилия бригадира */, leadMiddleName?: str /* Отчество бригадира */ }
type TenantMemberResult { accountID?: int /* Идентификатор учетной записи */, description?: str /* Описание */, firstName?: str /* Имя */, id?: int, lastName?: str /* Фамилия */, middleName?: str /* Отчество */ }
type TenantMemberTokensResult { oneTimeLoginToken?: TokenResult, refreshToken?: TokenResult, serviceToken?: TokenResult }
type TenantOwnerResult { accountID?: int /* Идентификатор учетной записи */, email?: str /* Почтовый адрес */, firstName?: str /* Имя */, lastName?: str /* Фамилия */, middleName?: str /* Отчество */, mobilePhone?: str /* Номер телефона */, tenantMemberID?: int /* Идентификатор владельца тенанта */, userID?: int /* Идентификатор пользователя */ }
type TokenResult { created?: datetime /* Дата создания токена */, validTill?: datetime /* Срок действия токена */ }
type TotalCountTenantLicenseResult { companiesCount?: int /* Количество компаний */, publicTaskTemplatesCount?: int /* Количество публичных шаблонов задач */, techniciansCount?: int /* Количество технических специалистов */ }
type UploadAttachmentResult { attachmentID?: int, publicUrl?: str, size?: int }
type UserActionDataOfADMUAAttributeData { data: ADMUAAttributeData[], userID: int }
type UserActionDataOfShort { data: int[], userID: int }
type UserAddProjection { id?: int, isEmailVerified?: bool, isMobilePhoneVerified?: bool, isNewAccount?: bool, isPasswordDefined?: bool, tenantID?: int, tenantMemberID?: int, userID?: int, verificationRequestValidTill?: datetime }
type UserAttributesResult { attributeID?: int /* Идентификатор атрибута */, attributeName?: str /* Наименование атрибута */, attributeType?: AttributeTypeResult, domain?: DomainResult, isExistsUserAttribute?: bool /* Является ли атрибут привязанным к пользователю */, listOfValues?: map<str> /* Список допустимых значений атрибута */, sortOrder?: int /* Порядковый номер для сортировки */, tenantID?: int /* Идентификатор Тенанта */, userID?: int /* Идентификатор пользователя */, value?: str /* Значение атрибута */ }
type UserGeolocationDto { coordinateAccuracyID?: int, userID?: int }
type UserGeolocationSettings { coordinateAccuracy?: CoordinateAccuracy, tenantID?: int /* Идентификатор тенанта */, userID?: int /* Идентификатор пользователя */ }
type UserProfileResult { avatarUrl?: str /* Url-к аватарке пользователя */, averageRating?: float /* Средний рейтинг сотрудника */, email?: str /* Адрес электронной почты */, employments?: EmploymentUserProfileResult[] /* Данные о трудоустройстве пользователя */, firstName?: str /* Имя */, geoTrackingMode?: IdNameResultOfByte, isCustomer?: bool /* Признак клиента */, isDelegationOn?: bool /* Флаг активации делегирования */, isEmailVerified?: bool /* Признак верифицированного адреса электронной почты */, isMobilePhoneVerified?: bool /* Признак верифицированного номера мобильного телефона */, isTeam?: bool /* Признак бригады */, isTechnician?: bool /* Признак полевого инженера */, lastName?: str /* Фамилия */, middleName?: str /* Отчество */, mobilePhone?: str /* Номер мобильного телефона */, otherPhone?: str /* Прочий номер телефона */, sex?: IdNameResultOfByte, userID?: int /* Идентификатор пользователя */, workPhone?: str /* Номер рабочего телефона */ }
type UserRelevance { district?: int /* Релевантность по участку */, onShift?: int /* Релевантность по нахождению на смене */, responsibility?: int /* Релевантность по ответственности */, skill?: int /* Релевантность по навыкам */, workType?: int /* Релевантность по виду работ */ }
type UserRoleAddProjection { roleID?: int, tenantID?: int, userID?: int }
type UserShortResult { avatarUrl?: str /* Url-к аватарке пользователя */, deleted?: datetime /* Метка времени удаления пользователя (UTC) */, email?: str /* Адрес электронной почты */, employments?: EmploymentShortResult[] /* Занятость сотрудника */, firstName?: str /* Имя */, isCustomer?: bool /* Признак клиента */, isEmailVerified?: bool /* Признак верифицированного адреса электронной почты */, isMobilePhoneVerified?: bool /* Признак верифицированного номера мобильного телефона */, isTeam?: bool /* Признак бригады */, isTechnician?: bool /* Признак полевого инженера */, lastName?: str /* Фамилия */, lastSeen?: datetime /* Метка времени последнего запроса на API */, middleName?: str /* Отчество */, mobilePhone?: str /* Номер мобильного телефона */, otherPhone?: str /* Прочий номер телефона */, rate?: float /* Ставка сотрудника в час */, rateCurrency?: CurrencyResult, sortOrder?: int /* Индекс сортировки */, userID?: int /* Идентификатор пользователя */, workPhone?: str /* Номер рабочего телефона */ }
type UserStartPageDto { mobilePage?: str, userID?: int, webPage?: str }
type UserTaskActualityResult { assigned?: int /* Количество назначенных заявок */, requested?: int /* Количество поданных заявок */ }
type UserWarehousesData { userID: int, warehouseIDs: int[] }
```
