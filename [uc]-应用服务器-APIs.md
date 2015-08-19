geo/trace
	GeoService.calculateDistance(location1, location2) : distance
	GeoService.queryCountryCodeByLocation(location) : countryCode

user/loginViaWeixin
user/loginViaWeibo
user/update
user/updatePortrait
user/updateBackground

itemFeeding/recommendation
itemFeeding/favorite

tradeFeeding/asSeller
tradeFeeding/asBuyer
tradeFeeding/byItem


wish/publish
	_createItem
	_createTrade
wish/accept
	_updateItem
		item.accept = true;
	GeoService.queryCountryCodeByName(countryName) : countryCode
	SegmentationService.segmentItemName(itemName) : words
	SegmentationService.segmentCountry(countryCode) : words
	SegmentationService.segmentBrand(brand) : words
	SearchService.deltaUpdateWeight(fromTradeStatus, toTradeStatus) : void // trade.weigth, word.weight
wish/reject
	_updateItem
		item.accept = false;
	PaymentService.refund(trade) : void// WeChatPaymentServiceImpl, AliPaymentServiceImpl
wish/follow
	_createTrade
	SearchService.deltaUpdateWeight(fromTradeStatus, toTradeStatus) : void

trade/prepay
	PaymentService.getPrepayId(trade) : void
trade/payCallback (alipay/wechat callback)
	PaymentService.parseCallbackParams(trade, params) : void
trade/postpay
	PaymentService.refreshPayStatus(trade) : void
trade/assignToMe
trade/unassign
trade/deliver
	PaymentService.notifyDeliver(trade) : void
trade/receipt
trade/complain
trade/cancel

TBD

resetBrands
rebuildWords

search/segment
trade/getReport
search/hot
search/suggestions
feeding/search

----------------------
items
	name
	country
	countryCode
	brand
	nameWords
	countryWords
	categoryWords
	brandWords
	weight
	accept

trades
	ownerRef
	assigneeRef

countries
	code
	words

brands
	code
	words

words
	word
	type
	weight