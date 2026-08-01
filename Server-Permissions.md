# List of Permissions

Ownership of an entry is determined solely based on UUID, ignoring the username.

Note <code>xxx/self/yyy</code> permissions are automatically given when a user has an equivalent <code>xxx/anyone/yyy</code> permission. Explicitly denying the <code>xxx/self/yyy</code> version does not change that.

<code>/entry/author</code> and <code>/entry/verified</code> are not included under <code>/entry/(self|anyone)/edit</code> to prevent accidentally granting these more powerful permissions when granting the whole group (<code>/entry/(self|anyone)</code>).

<table>
  <thead>
    <tr>
      <th>Permission</th>
      <th>Allows the user to ...</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan=2>/connect</th>
    </tr>
    <tr>
      <td>/connect</td>
      <td>connect to the server</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th colspan=2>/config</th>
    </tr>
    <tr>
      <td>/config/lock</td>
      <td>lock the config</td>
    </tr>
    <tr>
      <td>/config/edit</td>
      <td>edit the config</td>
    </tr>
    <tr>
      <td>/config/list</td>
      <td>view the config</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th colspan=2>/entry</th>
    </tr>
    <tr>
      <td>/entry/lock</td>
      <td>lock all entries</td>
    </tr>
    <tr>
      <td>/entry/self/add</td>
      <td>
        add entries with themself listed as author
        <ul>
          <li>If the username is incorrect, this must be combined with <code>/entry/author/incorrect_username</code></li>
          <li>If the entry is verified, this must be combined with <code>/entry/verified/self/add/verify</code></li>
          <li>If the entry is unverified, this must be combined with <code>/entry/verified/self/add/unverify</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>/entry/self/edit/name</td>
      <td>edit the name of their own* entries</td>
    </tr>
    <tr>
      <td>/entry/self/edit/nbt</td>
      <td>edit the NBT of their own* entries</td>
    </tr>
    <tr>
      <td>/entry/self/edit/type</td>
      <td>edit the type of their own* entries</td>
    </tr>
    <tr>
      <td>/entry/self/edit/data_version</td>
      <td>edit the data version of their own* entries</td>
    </tr>
    <tr>
      <td>/entry/self/remove</td>
      <td>remove their own* entries</td>
    </tr>
    <tr>
      <td>/entry/self/get</td>
      <td>read their own entries by ID (not including the NBT)</td>
    </tr>
    <tr>
      <td>/entry/self/export</td>
      <td>export their own entries (read the NBT)</td>
    </tr>
    <tr>
      <td>/entry/self/list</td>
      <td>
        list their own entries
        <ul>
          <li>If the filter doesn't specify an author UUID, it is automatically filled with the user's UUID</li>
          <li>If the filter does specify an author UUID, and it doesn't match the user's UUID, the request fails</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>/entry/anyone/add</td>
      <td>
        add entries with anyone listed as author
        <ul>
          <li>If the username is incorrect, this must be combined with <code>/entry/author/incorrect_username</code></li>
          <li>If the entry is verified, this must be combined with <code>/entry/verified/anyone/add/verify</code></li>
          <li>If the entry is unverified, this must be combined with <code>/entry/verified/anyone/add/unverify</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>/entry/anyone/edit/name</td>
      <td>edit the name of all* entries</td>
    </tr>
    <tr>
      <td>/entry/anyone/edit/nbt</td>
      <td>edit the NBT of all* entries</td>
    </tr>
    <tr>
      <td>/entry/anyone/edit/type</td>
      <td>edit the type of all* entries</td>
    </tr>
    <tr>
      <td>/entry/anyone/edit/data_version</td>
      <td>edit the data version of all* entries</td>
    </tr>
    <tr>
      <td>/entry/anyone/remove</td>
      <td>remove all* entries</td>
    </tr>
    <tr>
      <td>/entry/anyone/get</td>
      <td>read all entries by ID (not including the NBT)</td>
    </tr>
    <tr>
      <td>/entry/anyone/export</td>
      <td>export all entries (read the NBT)</td>
    </tr>
    <tr>
      <td>/entry/anyone/list</td>
      <td>list all entries</td>
    </tr>
    <tr>
      <td>/entry/author/self/uuid</td>
      <td>
        edit the author UUID on their own entries
        <ul>
          <li>If the entry is not unverified or being set to unverified in the same request (using <code>/entry/verified/self/edit/unverify</code>), then this must be combined with <code>/entry/verified/anyone/edit/verify</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>/entry/author/self/username</td>
      <td>
        edit the username on their own* entries
        <ul>
          <li>If the username is incorrect, this must be combined with <code>/entry/author/incorrect_username</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>/entry/author/anyone/uuid</td>
      <td>
        edit the author UUID on all* entries
        <ul>
          <li>If the original entry is verified, and the user doesn't have <code>/entry/verified/anyone/edit/verify</code>, the final entry can still be verified if the UUID is being set to the user's UUID and the user has both <code>/entry/verified/anyone/edit/unverify</code> and <code>/entry/verified/self/edit/verify</code></li>
          <li>If the original entry is verified, and the user doesn't have <code>/entry/verified/anyone/edit/unverify</code>, the final entry can still be unverified if the UUID is being set to the user's UUID and the user has both <code>/entry/verified/anyone/edit/verify</code> and <code>/entry/verified/self/edit/unverify</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>/entry/author/anyone/username</td>
      <td>
        edit the username on all* entries
        <ul>
          <li>If the username is incorrect, this must be combined with <code>/entry/author/incorrect_username</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>/entry/author/incorrect_username</td>
      <td>introduce incorrect usernames when adding and editing entries when combined with <code>/entry/(self|anyone)/add</code> and <code>/entry/author/(self|anyone)/username</code> respectively</td>
    </tr>
    <tr>
      <td>/entry/verified/self/add/verify</td>
      <td>add verified entries with themself listed as author when combined with <code>/entry/self/add</code></td>
    </tr>
    <tr>
      <td>/entry/verified/self/add/unverify</td>
      <td>add unverified entries with themself listed as author when combined with <code>/entry/self/add</code></td>
    </tr>
    <tr>
      <td>/entry/verified/self/edit/verify</td>
      <td>edit their own unverified entries to become verified and edit their own verified entries</td>
    </tr>
    <tr>
      <td>/entry/verified/self/edit/unverify</td>
      <td>
        edit their own verified entries to become unverified
        <ul>
          <li>Unlike <code>/entry/verified/self/edit/verify</code>, this is not required for editing their own unverified entries</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>/entry/verified/anyone/add/verify</td>
      <td>add verified entries with anyone listed as author when combined with <code>/entry/anyone/add</code></td>
    </tr>
    <tr>
      <td>/entry/verified/anyone/add/unverify</td>
      <td>add unverified entries with anyone listed as author when combined with <code>/entry/anyone/add</code></td>
    </tr>
    <tr>
      <td>/entry/verified/anyone/edit/verify</td>
      <td>edit all unverified entries to become verified and edit all verified entries</td>
    </tr>
    <tr>
      <td>/entry/verified/anyone/edit/unverify</td>
      <td>
        edit all verified entries to become unverified
        <ul>
          <li>Unlike <code>/entry/verified/anyone/edit/verify</code>, this is not required for editing all unverified entries</li>
        </ul>
      </td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th colspan=2>/tag</th>
    </tr>
    <tr>
      <td>/tag/lock</td>
      <td>lock all tags</td>
    </tr>
    <tr>
      <td>/tag/add</td>
      <td>add tags</td>
    </tr>
    <tr>
      <td>/tag/edit/name</td>
      <td>edit the name of tags</td>
    </tr>
    <tr>
      <td>/tag/edit/color</td>
      <td>edit the color of tags</td>
    </tr>
    <tr>
      <td>/tag/remove</td>
      <td>remove tags</td>
    </tr>
    <tr>
      <td>/tag/get</td>
      <td>read tags by name</td>
    </tr>
    <tr>
      <td>/tag/list</td>
      <td>
        list tags
        <ul>
          <li>If filtering for an entry owned by the user, this must be combined with <code>/tag/self/filter</code></li>
          <li>If filtering for an entry owned by anyone, this must be combined with <code>/tag/anyone/filter</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>/tag/self/attach</td>
      <td>attach tags to their own* entries</td>
    </tr>
    <tr>
      <td>/tag/self/detach</td>
      <td>detach tags from their own* entries</td>
    </tr>
    <tr>
      <td>/tag/self/filter</td>
      <td>list tags attached to their own entries when combined with <code>/tag/list</code></td>
    </tr>
    <tr>
      <td>/tag/anyone/attach</td>
      <td>attach tags to all* entries</td>
    </tr>
    <tr>
      <td>/tag/anyone/detach</td>
      <td>detach tags from all* entries</td>
    </tr>
    <tr>
      <td>/tag/anyone/filter</td>
      <td>list tags attached to all entries when combined with <code>/tag/list</code></td>
    </tr>
  </tbody>
</table>

\*The entry must be unverified unless the user has <code>/entry/verified/(self|anyone)/edit/verify</code>. To satisfy this requirement, the edit request could include setting verified to false if it is not already (requires <code>/entry/verified/(self|anyone)/edit/unverify</code>). If the request is not an edit request (for example, attaching a tag), unverifying and the operation in question cannot be combined into one request, so an edit request must be sent first.

# Permissions for Editing Author UUID and Verified

Here are tables summarizing the different permissions required for different operations. Note that it is not possible to edit the author UUID without considering verification status.

<table>
  <caption>Editing Verified Only</caption>
  <thead>
    <tr>
      <th></th>
      <th>Verify</th>
      <th>Unverify</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope=row>Owned by user</th>
      <td><code>/entry/verified/self/edit/verify</code></td>
      <td><code>/entry/verified/self/edit/unverify</code></td>
    </tr>
    <tr>
      <th scope=row>Owned by anyone</th>
      <td><code>/entry/verified/anyone/edit/verify</code></td>
      <td><code>/entry/verified/anyone/edit/unverify</code></td>
    </tr>
  </tbody>
</table>

The following table assumes useless edits (eg. explicitly unverifying an unverified entry) are stripped from the request before being sent.

<table>
  <caption>Editing Author UUID and Verified</caption>
  <thead>
    <tr>
      <th colspan=3 rowspan=3></th>
      <th colspan=4>To</th>
    </tr>
    <tr>
      <th colspan=2>Owned by user</th>
      <th colspan=2>Owned by anyone</th>
    </tr>
    <tr>
      <th>Verified</th>
      <th>Unverified</th>
      <th>Verified</th>
      <th>Unverified</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope=row rowspan=4>From</th>
      <th scope=row rowspan=2>Owned by user</th>
      <th scope=row>Verified</th>
      <td></td>
      <td>
        <code>/entry/verified/self/edit/unverify</code>
      </td>
      <td>
        <code>/entry/author/self/uuid</code><br>
        <code>/entry/verified/anyone/edit/verify</code>
      </td>
      <td>
        <code>/entry/author/self/uuid</code><br>
        <code>/entry/verified/self/edit/unverify</code>
      </td>
    </tr>
    <tr>
      <th scope=row>Unverified</th>
      <td>
        <code>/entry/verified/self/edit/verify</code>
      </td>
      <td></td>
      <td>
        <code>/entry/author/self/uuid</code><br>
        <code>/entry/verified/anyone/edit/verify</code>
      </td>
      <td>
        <code>/entry/author/self/uuid</code>
      </td>
    </tr>
    <tr>
      <th scope=row rowspan=2>Owned by anyone</th>
      <th scope=row>Verified</th>
      <td>
        <code>/entry/author/anyone/uuid</code><br>
        (<code>/entry/verified/anyone/edit/verify</code> OR<br>
        <code>/entry/verified/anyone/edit/unverify</code><br>
        <code>/entry/verified/self/edit/verify</code>)
      </td>
      <td>
        <code>/entry/author/anyone/uuid</code><br>
        (<code>/entry/verified/anyone/edit/unverify</code> OR<br>
        <code>/entry/verified/anyone/edit/verify</code><br>
        <code>/entry/verified/self/edit/unverify</code>)
      </td>
      <td>
        <code>/entry/author/anyone/uuid</code><br>
        <code>/entry/verified/anyone/edit/verify</code>
      </td>
      <td>
        <code>/entry/author/anyone/uuid</code><br>
        <code>/entry/verified/anyone/edit/unverify</code>
      </td>
    </tr>
    <tr>
      <th scope=row>Unverified</th>
      <td>
        <code>/entry/author/anyone/uuid</code><br>
        <code>/entry/verified/self/edit/verify</code>
      </td>
      <td>
        <code>/entry/author/anyone/uuid</code>
      </td>
      <td>
        <code>/entry/author/anyone/uuid</code><br>
        <code>/entry/verified/anyone/edit/verify</code>
      </td>
      <td>
        <code>/entry/author/anyone/uuid</code>
      </td>
    </tr>
  </tbody>
</table>

# Default Roles

Note that roles do not start with a slash, while permissions do.

<table>
  <thead>
    <tr>
      <th>Role</th>
      <th>Permissions</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>admin</td>
      <td>
        /
      </td>
    </tr>
    <tr>
      <td>contributor_anyone</td>
      <td>
        /connect<br>
        /config/list<br>
        /entry/anyone<br>
        /entry/author/anyone<br>
        /entry/verified/self/add/verify<br>
        /entry/verified/self/edit/verify<br>
        /entry/verified/anyone/add/unverify<br>
        /entry/verified/anyone/edit/unverify<br>
        /tag/get<br>
        /tag/list<br>
        /tag/anyone
      </td>
    </tr>
    <tr>
      <td>contributor_self</td>
      <td>
        /connect<br>
        /config/list<br>
        /entry/self<br>
        /entry/author/self/username<br>
        /entry/verified/self/add/verify<br>
        /entry/verified/self/edit/verify<br>
        /tag/get<br>
        /tag/list<br>
        /tag/self
      </td>
    </tr>
    <tr>
      <td>viewer_anyone</td>
      <td>
        /connect<br>
        /config/list<br>
        /entry/anyone/get<br>
        /entry/anyone/export<br>
        /entry/anyone/list<br>
        /tag/get<br>
        /tag/list<br>
        /tag/anyone/filter
      </td>
    </tr>
    <tr>
      <td>viewer_self</td>
      <td>
        /connect<br>
        /config/list<br>
        /config/self/get<br>
        /config/self/export<br>
        /config/self/list<br>
        /tag/get<br>
        /tag/list<br>
        /tag/self/filter
      </td>
    </tr>
  </tbody>
</table>

# Permission Matchers

There are several different ways to refer to permission(s):
* `/tag/remove` (permission): Selects only the permission `/tag/remove`
* `/config` or `/config/` (permission group): Selects all permissions starting with `/config/`
* `viewer_self` (role): Selects all permissions assigned to the role `viewer_self` (see above)

# Recommended Role Configurations

<table>
  <thead>
    <tr>
      <th>Server Purpose</th>
      <th>Granted Roles</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Personal (not accessible from the internet)</td>
      <td>
        Anyone: <code>admin</code>
      </td>
    </tr>
    <tr>
      <td>Public Sharing</td>
      <td>
        Anyone: <code>viewer_anyone</code>, <code>contributor_self</code><br>
        Maintainers: <code>contributor_anyone</code><br>
        Owner: <code>admin</code>
      </td>
    </tr>
    <tr>
      <td>Public Curated Collection</td>
      <td>
        Anyone: <code>viewer_anyone</code><br>
        Maintainers: <code>contributor_anyone</code><br>
        Owner: <code>admin</code>
      </td>
    </tr>
    <tr>
      <td>Private Collections</td>
      <td>
        Anyone: <code>contributor_self</code><br>
        Owner: <code>admin</code>
      </td>
    </tr>
    <tr>
      <td>Archive</td>
      <td>
        Anyone: <code>viewer_anyone</code>
      </td>
    </tr>
  </tbody>
</table>
