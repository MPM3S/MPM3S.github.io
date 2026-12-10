# Known issues

Problems and limitations in the current release, and how to work around them. For common questions, see the [FAQs](faqs.md).

<div class="small-table" markdown>

| Issue | Affects | Workaround |
|---|---|---|
| MPM3S.jl is a private repository, so downloading the code or the container needs a GitHub token. | All installs | Add your GitHub account and a [token](https://github.com/settings/tokens) with `repo` and `read:packages` ticked, as in the note at the top of [Julia (PC)](../GettingStarted/julia.md). |
| Gmsh does not run on Google Colab, so a new `.stl` file cannot be meshed there. | [Cloud computing](../GettingStarted/cloud.md) | Make the `"mesh cache"` text file on your own computer and upload it next to the `.stl` file, as in [Your own problems](../GettingStarted/cloud.md#your-own-problems). The tutorials' `.stl` files already come with theirs. |
| Colab wipes its machine when a session ends, so the Julia packages are lost. | [Cloud computing](../GettingStarted/cloud.md) | The `MPM3S` folder stays in your Drive. Reinstall the packages at the start of each session, as in [Starting a new session](../GettingStarted/cloud.md#starting-a-new-session). |
| The container image for a new release is published the night after the release. | [Docker and containers](../GettingStarted/containers.md) | Wait a day, or install [with Julia](../GettingStarted/julia.md) in the meantime. |
| Most development and testing is done on Linux, with Julia 1.12. | Windows, macOS, Julia before 1.12 | Windows and macOS are supported, but use Julia 1.12 or newer. |
| Very deep mesh refinement could hang, or stop with a CUDA `ILLEGAL_ADDRESS` error, when the refinement depth used every bit of the cell index. The cause has not yet been found. | Analyses with deep refinement | Worked around: MPM3S now keeps a spare bit by choosing a larger index type. If you still see a hang or this error, please report it. |

</div>

## Reporting an issue

If you find a problem that is not listed here, please email [the admin team](mailto:ADMIN_EMAIL) with the input file, the MPM3S version (at the top of `README.md`), and the full error message.
