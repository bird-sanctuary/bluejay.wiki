https://github.com/bird-sanctuary/bluejay.wiki.gitcorp-jones-damarcus:masterimport requests

url = "https://api.vectorshift.ai/api/chatbots/conversations/delete"

headers = {
    "Api-Key": "your_api_key",
}

conversation_ids = [
  // deletable_conversation_id_1,
  // deletable_conversation_id_2,
  // ...
]

body = {
    "conversation_ids": conversation_ids
}

response = requests.delete(url, headers=headers, data=body)
response = response.json()import requests

url = "https://api.vectorshift.ai/api/chatbots/conversations/delete"

headers = {
    "Api-Key": "your_api_key",
}

conversation_ids = [
  // deletable_conversation_id_1,
  // deletable_conversation_id_2,
  // ...
]

body = {
    "conversation_ids": conversation_ids
}

response = requests.delete(url, headers=headers, data=body)
response = response.json()