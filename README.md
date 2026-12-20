# vidIQ for YouTube creators

Use [vidIQ](https://vidiq.com/mcp/) to research video ideas, check channel performance, and
prepare your next upload. The plugin includes 15 workflows and connects to the hosted
vidIQ MCP server at `https://mcp.vidiq.com/mcp`.

## Connect your account

1. Install the vidIQ plugin. In Claude Code, run
   `claude plugin install vidiq --marketplace vid-io/vidiq-mcp#claude-directory` in your terminal.
2. Open the MCP connections in your client. In Claude Code, use `/mcp`.
3. Select vidIQ. Sign in to your vidIQ account in the browser and authorize the connection.
4. Ask “Which YouTube channels are connected to my vidIQ account?”
5. If you have several channels, specify the channel you want to use.

If the tools are missing, check that the plugin is on. Restart the client and check the connection.
If the wrong account appears, disconnect vidIQ and sign in again with the correct account.
See the [setup guide](https://support.vidiq.com/en/articles/15082430-vidiq-mcp)
and the [plugin installation guide](https://code.claude.com/docs/en/plugins/install).

## Creator workflows

Describe the result you want. The assistant selects a workflow from your request.

| Workflow | Example request |
| --- | --- |
| [Get Started](skills/vidiq-get-started/SKILL.md) | Which channel am I using, and how many credits do I have? |
| [YouTube SEO](skills/vidiq-youtube-seo/SKILL.md) | Which search terms should I use for a beginner’s guide to sourdough? |
| [Trend Radar](skills/vidiq-trend-radar/SKILL.md) | Which home baking topics are getting more views this week? |
| [Competitor Watchlist](skills/vidiq-competitor-watchlist/SKILL.md) | Which channels should I track? Show me the list before you change it. |
| [New Upload Review](skills/vidiq-new-upload-review/SKILL.md) | How do the first 24 hours of my new video compare with my last five uploads? |
| [Retention Analysis](skills/vidiq-retention-analysis/SKILL.md) | Where do viewers leave my video, and what happens at those points? |
| [Comment Insights](skills/vidiq-comment-insights/SKILL.md) | Which questions about sourdough starters occur most often in my comments? |
| [Video Breakdown](skills/vidiq-video-breakdown/SKILL.md) | What does this video promise in its first 10 seconds? |
| [Packaging Studio](skills/vidiq-packaging-studio/SKILL.md) | Write three titles and create a thumbnail for this script. |
| [Video Metadata](skills/vidiq-video-metadata/SKILL.md) | Show me the current title and description before you apply my changes. |
| [Shorts Inspiration](skills/vidiq-shorts-inspiration/SKILL.md) | Which formats from Reels and TikTok could I adapt for my Shorts? |
| [Video Generation](skills/vidiq-video-generation/SKILL.md) | Create a 15-second video of a loaf rising in the oven. |
| [Idea to Short](skills/vidiq-idea-to-short/SKILL.md) | Turn a common viewer question into a narrated Short with captions. |
| [Video Editing](skills/vidiq-video-editing/SKILL.md) | Trim the first five seconds and add the recording I supplied. |
| [Publishing](skills/vidiq-publishing/SKILL.md) | Prepare a draft for each social account. Wait for my approval before you publish. |

For background music, supply a recording you have permission to use.
The editing workflow can add that recording to the finished video or keep the original sound.

## Access, credits, and approval

- The hosted server supplies the tools. The available tools depend on your account and client.
- Private analytics require an authorized channel. Your client receives the results, and its privacy policy applies.
- Keep passwords, API keys, and access tokens out of chat.
- Some tools use vidIQ credits. Check your balance and the cost before you start a job.
- If a job stops responding, ask for its status before you start another job.
- Review account changes before you approve them. YouTube updates require owner access and verification.
- Check the draft, target accounts, time, settings, and cost before you approve a post.
  You cannot change or cancel a scheduled social post after submission.

## Help and support

Contact [vidIQ Support](https://support.vidiq.com/) for account, connection, or billing problems.
Report plugin documentation or workflow problems in [GitHub Issues](https://github.com/vid-io/vidiq-mcp/issues).
Keep private analytics and job URLs out of public reports.
Follow the [security policy](SECURITY.md) to report a vulnerability privately.

## License

The [Apache License 2.0](LICENSE) applies to the plugin files unless stated otherwise.
See [NOTICE](NOTICE) for copyright and trademark information.
The [Code of Conduct](CODE_OF_CONDUCT.md) uses the [CC BY 4.0 license](LICENSES/CC-BY-4.0.txt).
The [vidIQ Terms](https://vidiq.com/terms/) and [Privacy Policy](https://vidiq.com/privacy/) apply to the hosted service.

The vidIQ name and logos are trademarks of vidIQ, Inc.
The Apache License 2.0 does not grant permission to use those marks.
Modified versions must not imply affiliation with vidIQ or endorsement by vidIQ.
