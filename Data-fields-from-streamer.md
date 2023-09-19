## Data Fields
With mastodonpy [here](https://mastodonpy.readthedocs.io/en/stable/10_streaming.html#stream-endpoints) streaming, you can collect data with the fields below (Here is the link to the full documentation [here](https://docs.joinmastodon.org/entities/Status/)).
* [id](https://docs.joinmastodon.org/entities/Status/#id): ID of the status in the database.
* [uri](https://docs.joinmastodon.org/entities/Status/#uri): URI of the status used for federation
* [created_at](https://docs.joinmastodon.org/entities/Status/#created_at): The date when this status was created
* [account](https://docs.joinmastodon.org/entities/Status/#account): The account that authored this status.
* [account_id](https://docs.joinmastodon.org/entities/Status/#account): The account id that authored this status.
* [content](https://docs.joinmastodon.org/entities/Status/#content): HTML-encoded status content.
* [visibility](https://docs.joinmastodon.org/entities/Status/#visibility): Toot visibility ('public', 'unlisted', 'private', or 'direct')
* [sensitive](https://docs.joinmastodon.org/entities/Status/#sensitive): Is this status marked as sensitive content?
* [spoiler_text](https://docs.joinmastodon.org/entities/Status/#spoiler_text): Subject or summary line, below which status content is collapsed until expanded.
* [media_attachments](https://docs.joinmastodon.org/entities/Status/#media_attachments): Media that is attached to this status.
* [mentions](https://docs.joinmastodon.org/entities/Status/#mentions): Mentions of users within the status content.
* [tags](https://docs.joinmastodon.org/entities/Status/#tags): Hashtags used within the status content.
* [emojis](https://docs.joinmastodon.org/entities/Status/#emojis): Custom emoji to be used when rendering status content.
* [url](https://docs.joinmastodon.org/entities/Status/#url): A link to the status’s HTML representation.
* [in_reply_to_id](https://docs.joinmastodon.org/entities/Status/#in_reply_to_id): ID of the status being replied to.
* [in_reply_to_account_id](https://docs.joinmastodon.org/entities/Status/#in_reply_to_account_id): ID of the account that authored the status being replied to.
* [reblog](https://docs.joinmastodon.org/entities/Status/#reblog): The status being reblogged.
* [poll](https://docs.joinmastodon.org/entities/Status/#poll): The poll attached to the status.
* [card](https://docs.joinmastodon.org/entities/Status/#card): Preview card for links included within status content.
* [language](https://docs.joinmastodon.org/entities/Status/#language): Primary language of this status.
* [edited_at](https://docs.joinmastodon.org/entities/Status/#edited_at): Timestamp of when the status was last edited.

These fields are currently NOT accessible via mastodonpy package (as of 09/05/2023) or they might require a token via an authorized user.
* [application OPTIONAL](https://docs.joinmastodon.org/entities/Status/#application): The application used to post this status.
* [favourites_count](https://docs.joinmastodon.org/entities/Status/#favorites_count): How many favourites this status has received.
* [reblogs_count](https://docs.joinmastodon.org/entities/Status/#reblogs_count): How many reblogs this status has received.
* [replies_count](https://docs.joinmastodon.org/entities/Status/#replies_count): How many replies this status has received.
* [favourited OPTIONAL](https://docs.joinmastodon.org/entities/Status/#favourited): If the current token has an authorized user: Have you favourited this status?
* [reblogged OPTIONAL](https://docs.joinmastodon.org/entities/Status/#reblogged): If the current token has an authorized user: Have you boosted this status?
* [muted OPTIONAL](https://docs.joinmastodon.org/entities/Status/#muted): If the current token has an authorized user: Have you muted notifications for this status’s conversation?
* [bookmarked OPTIONAL](https://docs.joinmastodon.org/entities/Status/#bookmarked): The number of replies to this status.
* [pinned OPTIONAL](https://docs.joinmastodon.org/entities/Status/#pinned): If the current token has an authorized user: Have you pinned this status? Only appears if the status is pinnable.
* [filtered OPTIONAL](https://docs.joinmastodon.org/entities/Status/#filtered): A poll dict if a poll is attached to this status

## Data files and structure
Currently, the streamer saves Mastodon data in a `.json` file. See this [link](https://docs.joinmastodon.org/entities/Status/#example) for example JSON of the response.
* Note that some of the data fields (`account`, `media_attachments`, `mentions`, `tags`, `emojis`, `card`)(along with their subfields) have a variable-nested JSON data structure (i.e., the structure is not consistent across entries). For example, a post could have `0...N` tags. Thus if you trying to process into `.csv` or delimitated text file (for data analysis) you need to create a function that processes the JSON files dynamically by determining the unique set of keys across all entries and using that to create the CSV header (e.g., `tags_1`, `tags_2`, ... `tags_N`).

## How to connect to the streamer.
Used Mastodonpy package to connect to the instance. [here](https://mastodonpy.readthedocs.io/en/stable/index.html). For the streaming, used the StreamListener which is used to call the onUpdate method. It will grab the `A new status has appeared. status is the parsed status dict describing the status`.
* To connect the instance, install the `pip3 install Mastodon.py`
* Import the package `from mastodon import Mastodon, StreamListener `
* Here is the reference link to implementation. [code](https://github.com/osome-iu/OSoMeMastodonStreamer/blob/main/mastodon_streamer/streamer.py)



