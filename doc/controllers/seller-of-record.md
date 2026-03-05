# Seller of Record

```python
seller_of_record_controller = client.seller_of_record
```

## Class Name

`SellerOfRecordController`

## Methods

* [Register Payment Method](../../doc/controllers/seller-of-record.md#register-payment-method)
* [Register Seller of Record](../../doc/controllers/seller-of-record.md#register-seller-of-record)


# Register Payment Method

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The register-payment-method call notifies Boku to initiate the onboarding of a payment method. Once the payment method is "approved", the seller of record can accept payments using the requested payment method.

```python
def register_payment_method(self,
                           body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RegisterPaymentMethodRequest`](../../doc/models/register-payment-method-request.md) | Body, Required | - |

## Response Type

[`RegisterPaymentMethodResponse`](../../doc/models/register-payment-method-response.md)

## Example Usage

```python
body = RegisterPaymentMethodRequest(
    country='GB',
    merchant_id='merchantOfRecord',
    merchant_request_id='1002001',
    seller_of_record=SellerOfRecord(
        id='5kt87k0virro71w3ex78j105'
    ),
    payment_method='kakaopay'
)

result = seller_of_record_controller.register_payment_method(body)
print(result)
```

## Example Response *(as XML)*

```xml
<register-payment-method-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <country>GB</country>
  <merchant-id>merchantOfRecord</merchant-id>
  <merchant-request-id>1002001</merchant-request-id>
  <seller-of-record-id>5kt87k0virro71w3ex78j105</seller-of-record-id>
  <payment-method>kakaopay</payment-method>
  <payment-method-status>pending</payment-method-status>
</register-payment-method-response>
```


# Register Seller of Record

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The 'register-seller-of-record' API collects required information for the seller of record to be onboarded on the Boku platform. Information provided here may be used to enable the seller of record with various payment methods. This API call returns a response with a seller-of-record-id, which will be used in subsequent API calls.

```python
def register_seller_of_record(self,
                             body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RegisterSellerOfRecordRequest`](../../doc/models/register-seller-of-record-request.md) | Body, Required | - |

## Response Type

[`RegisterSellerOfRecordResponse`](../../doc/models/register-seller-of-record-response.md)

## Example Usage

```python
body = RegisterSellerOfRecordRequest(
    business_details=BusinessDetails(
        business_address='735 Battery St, San Francisco, CA 94111',
        business_contact_number='14155551234',
        business_contact_person='Bob Smith',
        business_legal_name='Tickets Inc.',
        business_registration_number='345345',
        doing_business_as='tickets.com',
        merchant_category_code='7929',
        business_category='Tickets',
        business_url='https://www.tickets.com'
    ),
    country='GB',
    merchant_id='merchantOfRecord',
    merchant_request_id='1002001'
)

result = seller_of_record_controller.register_seller_of_record(body)
print(result)
```

## Example Response *(as XML)*

```xml
<register-seller-of-record-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <country>GB</country>
  <merchant-id>merchantOfRecord</merchant-id>
  <merchant-request-id>1002001</merchant-request-id>
  <seller-of-record-id>5kt87k0virro71w3ex78j105</seller-of-record-id>
  <seller-of-record-status>approved</seller-of-record-status>
</register-seller-of-record-response>
```

