load("//rules:doc.bzl", "doc_section")

doc_section(
    name = "docs",
    data = [":data"],
    index = "index.md",
    slug = "last-mile",
    visibility = ["//visibility:public"],
)

filegroup(
    name = "data",
    srcs = glob(["*.pdf"]),
)
