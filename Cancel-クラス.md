外部から [`Awaitable`](./Awaitable-クラス) をキャンセルするためのクラスです。

<br />

## 目次

**[シグナル](#シグナル)**

* [`requested`](#requested)

**[プロパティ](#プロパティ)**

* [`is_requested`](#is_requested)

**[メソッド](#メソッド)**

* [`create`](#create) <sup>**static**</sup>
* [`canceled`](#canceled) <sup>**static**</sup>
* [`deferred`](#deferred) <sup>**static**</sup>
* [`timeout`](#timeout) <sup>**static**</sup>
* [`get_requested`](#get_requested) <sup>**virtual**</sup>
* [`request`](#request) <sup>**virtual**</sup>

<br />

## シグナル

`Cancel` は以下のシグナルを公開します。

<br />

### `requested`
<sup>`()`</sup>

キャンセルが要求されると発火します。

> [!IMPORTANT]
> [`is_requested`](#is_requested) が `true` の場合、このシグナルは発火しません。<br />
> 先に [`is_requested`](#is_requested) を確認するようにしてください。
>
> ```gdscript
> if not cancel.is_requested:
>     await cancel.requested # OK
> ```

<br />

## プロパティ

`Cancel` は以下のプロパティを公開します。

<br />

### `is_requested`
<sup>`: bool`</sup>

キャンセルが要求されていれば `true`、それ以外の場合は `false` を返します。

> [!TIP]
> 一度キャンセルが要求されると取り下げることはできず、それ以降必ず `true` を返します。

<br />

## メソッド

`Cancel` は以下のメソッドを公開します。

<br />

### `create`
<sup>`() -> Cancel`</sup> <sup>**static**</sup>

キャンセルされていない [Cancel] を作成します。

<br />

### `canceled`
<sup>`() -> Cancel`</sup> <sup>**static**</sup>

既にキャンセルが要求された状態の `Cancel` を作成します。

<br />

### `deferred`
<sup>`() -> Cancel`</sup> <sup>**static**</sup>

フレームの末尾でキャンセルを要求する `Cancel` を作成します。

<br />

### `timeout`
<sup>`(timeout_: float) -> Cancel`</sup> <sup>**static**</sup>

タイムアウトするとキャンセルを要求する `Cancel` を作成します。

<br />

### `get_requested`
<sup>`() -> bool`</sup> <sup>**virtual**</sup>

キャンセルが要求されていれば `true`、それ以外の場合は `false` を返します。

> [!NOTE]
> 継承先で実装する必要があります。

<br />

### `request`
<sup>`() -> void`</sup> <sup>**virtual**</sup>

キャンセルを要求します。

> [!NOTE]
> 継承先で実装する必要があります。

<br />

