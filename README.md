# Bruooker  import { ReactNode } from "react"
import { ReactNode } from "react"
import Link from "next/link"
import { signOut, useSession } from "next-auth/react"
import { useRouter } from "next/router"

export default function AdminLayout({ children }: { children: ReactNode }) {
  const { data: session, status } = useSession()
  const router = useRouter()

  if (status === "loading") return <p className="p-4">Carregando...</p>

  if (!session) {
    router.push("/login")
    return null
  }

  return (
    <div className="flex min-h-screen bg-gray-100">
      <aside className="w-64 bg-gray-900 text-white p-6 flex flex-col">
        <h2 className="text-3xl font-bold mb-8 cursor-pointer" onClick={() => router.push("/admin")}>
          Bruooker
        </h2>
        <nav className="flex flex-col gap-4 flex-grow">
          <Link href="/admin/clients"><a className="hover:bg-gray-700 p-2 rounded">Clientes</a></Link>
          <Link href="/admin/products"><a className="hover:bg-gray-700 p-2 rounded">Produtos</a></Link>
          <Link href="/admin/campaigns"><a className="hover:bg-gray-700 p-2 rounded">Campanhas</a></Link>
          <Link href="/admin/financials"><a className="hover:bg-gray-700 p-2 rounded">Financeiro</a></Link>
          <Link href="/admin/logistics"><a className="hover:bg-gray-700 p-2 rounded">Logística</a></Link>
          <Link href="/admin/production"><a className="hover:bg-gray-700 p-2 rounded">Produção</a></Link>
          <Link href="/admin/landing-view"><a className="hover:bg-gray-700 p-2 rounded">Landing View</a></Link>
          <Link href="/admin/landing-editor"><a className="hover:bg-gray-700 p-2 rounded">Landing Editor</a></Link>
        </nav>
        <button
          onClick={() => signOut({ callbackUrl: "/login" })}
          className="mt-auto bg-red-600 py-2 rounded hover:bg-red-700 transition"
        >
          Sair
        </button>
      </aside>
      <main className="flex-1 p-8 overflow-auto">
        <header className="mb-8">
          <h1 className="text-3xl font-semibold text-gray-800">Olá, {session.user?.name}</h1>
        </header>
        <section>{children}</section>
      </main>
    </div>
  )
}
import { useSession } from "next-auth/react"
import { useEffect } from "react"
import { useRouter } from "next/router"

export function useRoleGuard(allowedRoles: string[]) {
  const { data: session, status } = useSession()
  const router = useRouter()

  useEffect(() => {
    if (status === "loading") return
    if (!session || !allowedRoles.includes(session.user?.role || "")) {
      router.push("/403")
    }
  }, [session, status, allowedRoles, router])
}
export default function ForbiddenPage() {
  return (
    <div className="h-screen flex flex-col items-center justify-center bg-gray-50">
      <h1 className="text-4xl font-bold text-red-600 mb-6">Acesso Negado</h1>
      <p className="text-gray-700 text-lg">Você não tem permissão para acessar esta página.</p>
    </div>
  )
}
import { useState } from "react"
import useSWR from "swr"
import axios from "axios"
import AdminLayout from "@/components/admin/AdminLayout"
import { useRoleGuard } from "@/hooks/useRoleGuard"

interface Client {
  id: string
  nome: string
  email: string
  telefone: string
  endereco: string
}

export default function AdminClients() {
  useRoleGuard(["admin", "editor"])

  const fetcher = (url: string) => axios.get(url).then(res => res.data)
  const { data: clients, mutate } = useSWR<Client[]>("/api/clients", fetcher)

  const [editingClient, setEditingClient] = useState<Client | null>(null)
  const [showModal, setShowModal] = useState(false)
  const [form, setForm] = useState({
    nome: "",
    email: "",
    telefone: "",
    endereco: ""
  })

  function openModal(client?: Client) {
    if (client) {
      setForm(client)
      setEditingClient(client)
    } else {
      setForm({ nome: "", email: "", telefone: "", endereco: "" })
      setEditingClient(null)
    }
    setShowModal(true)
  }

  async function saveClient() {
    if (editingClient) {
      await axios.put("/api/clients", { id: editingClient.id, ...form })
    } else {
      await axios.post("/api/clients", form)
    }
    mutate()
    setShowModal(false)
  }

  async function deleteClient(id: string) {
    if (confirm("Deseja realmente excluir este cliente?")) {
      await axios.delete("/api/clients?id=" + id)
      mutate()
    }
  }

  return (
    <AdminLayout>
      <div>
        <button
          onClick={() => openModal()}
          className="mb-4 bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
        >
          Novo Cliente
        </button>

        <table className="w-full border-collapse border border-gray-300">
          <thead>
            <tr>
              <th className="border border-gray-300 p-2">Nome</th>
              <th className="border border-gray-300 p-2">Email</th>
              <th className="border border-gray-300 p-2">Telefone</th>
              <th className="border border-gray-300 p-2">Endereço</th>
              <th className="border border-gray-300 p-2">Ações</th>
            </tr>
          </thead>
          <tbody>
            {clients?.map(client => (
              <tr key={client.id}>
                <td className="border border-gray-300 p-2">{client.nome}</td>
                <td className="border border-gray-300 p-2">{client.email}</td>
                <td className="border border-gray-300 p-2">{client.telefone}</td>
                <td className="border border-gray-300 p-2">{client.endereco}</td>
                <td className="border border-gray-300 p-2 space-x-2">
                  <button
                    onClick={() => openModal(client)}
                    className="text-blue-600 hover:underline"
                  >
                    Editar
                  </button>
                  <button
                    onClick={() => deleteClient(client.id)}
                    className="text-red-600 hover:underline"
                  >
                    Excluir
                  </button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>

        {showModal && (
          <div className="fixed inset-0 bg-black bg-opacity-30 flex items-center justify-center">
            <div className="bg-white p-6 rounded shadow w-96">
              <h2 className="text-xl mb-4">{editingClient ? "Editar Cliente" : "Novo Cliente"}</h2>
              <form
                onSubmit={e => {
                  e.preventDefault()
                  saveClient()
                }}
              >
                <input
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Nome"
                  value={form.nome}
                  onChange={e => setForm({ ...form, nome: e.target.value })}
                  required
                />
                <input
                  type="email"
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Email"
                  value={form.email}
                  onChange={e => setForm({ ...form, email: e.target.value })}
                  required
                />
                <input
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Telefone"
                  value={form.telefone}
                  onChange={e => setForm({ ...form, telefone: e.target.value })}
                />
                <input
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Endereço"
                  value={form.endereco}
                  onChange={e => setForm({ ...form, endereco: e.target.value })}
                />
                <div className="flex justify-end gap-2">
                  <button
                    type="button"
                    onClick={() => setShowModal(false)}
                    className="px-4 py-2 rounded border"
                  >
                    Cancelar
                  </button>
                  <button
                    type="submit"
                    className="px-4 py-2 rounded bg-blue-600 text-white hover:bg-blue-700"
                  >
                    Salvar
                  </button>
                </div>
              </form>
            </div>
          </div>
        )}
      </div>
    </AdminLayout>
  )
}
import type { NextApiRequest, NextApiResponse } from "next"

let clients = [
  {
    id: "1",
    nome: "João da Silva",
    email: "joao@example.com",
    telefone: "123456789",
    endereco: "Rua A, 123"
  }
]

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method === "GET") {
    res.status(200).json(clients)
  } else if (req.method === "POST") {
    const { nome, email, telefone, endereco } = req.body
    const newClient = { id: String(Date.now()), nome, email, telefone, endereco }
    clients.push(newClient)
    res.status(201).json(newClient)
  } else if (req.method === "PUT") {
    const { id, nome, email, telefone, endereco } = req.body
    clients = clients.map(client =>
      client.id === id ? { id, nome, email, telefone, endereco } : client
    )
    res.status(200).json({ message: "Cliente atualizado" })
  } else if (req.method === "DELETE") {
    const { id } = req.query
    clients = clients.filter(client => client.id !== id)
    res.status(204).end()
  } else {
    res.status(405).end()
  }
}
import { useState } from "react"
import useSWR from "swr"
import axios from "axios"
import AdminLayout from "@/components/admin/AdminLayout"
import { useRoleGuard } from "@/hooks/useRoleGuard"

interface Product {
  id: string
  name: string
  price: number
  stock: number
  description: string
}

export default function AdminProducts() {
  useRoleGuard(["admin", "editor"])

  const fetcher = (url: string) => axios.get(url).then(res => res.data)
  const { data: products, mutate } = useSWR<Product[]>("/api/products", fetcher)

  const [editingProduct, setEditingProduct] = useState<Product | null>(null)
  const [showModal, setShowModal] = useState(false)
  const [form, setForm] = useState({
    name: "",
    price: 0,
    stock: 0,
    description: ""
  })

  function openModal(product?: Product) {
    if (product) {
      setForm(product)
      setEditingProduct(product)
    } else {
      setForm({ name: "", price: 0, stock: 0, description: "" })
      setEditingProduct(null)
    }
    setShowModal(true)
  }

  async function saveProduct() {
    if (editingProduct) {
      await axios.put("/api/products", { id: editingProduct.id, ...form })
    } else {
      await axios.post("/api/products", form)
    }
    mutate()
    setShowModal(false)
  }

  async function deleteProduct(id: string) {
    if (confirm("Deseja realmente excluir este produto?")) {
      await axios.delete("/api/products?id=" + id)
      mutate()
    }
  }

  return (
    <AdminLayout>
      <div>
        <button
          onClick={() => openModal()}
          className="mb-4 bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
        >
          Novo Produto
        </button>

        <table className="w-full border-collapse border border-gray-300 text-sm">
          <thead>
            <tr>
              <th className="border border-gray-300 p-2">Nome</th>
              <th className="border border-gray-300 p-2">Preço</th>
              <th className="border border-gray-300 p-2">Estoque</th>
              <th className="border border-gray-300 p-2">Descrição</th>
              <th className="border border-gray-300 p-2">Ações</th>
            </tr>
          </thead>
          <tbody>
            {products?.map(product => (
              <tr key={product.id}>
                <td className="border border-gray-300 p-2">{product.name}</td>
                <td className="border border-gray-300 p-2">R$ {product.price.toFixed(2)}</td>
                <td className="border border-gray-300 p-2">{product.stock}</td>
                <td className="border border-gray-300 p-2">{product.description}</td>
                <td className="border border-gray-300 p-2 space-x-2">
                  <button
                    onClick={() => openModal(product)}
                    className="text-blue-600 hover:underline"
                  >
                    Editar
                  </button>
                  <button
                    onClick={() => deleteProduct(product.id)}
                    className="text-red-600 hover:underline"
                  >
                    Excluir
                  </button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>

        {showModal && (
          <div className="fixed inset-0 bg-black bg-opacity-30 flex items-center justify-center">
            <div className="bg-white p-6 rounded shadow w-96">
              <h2 className="text-xl mb-4">{editingProduct ? "Editar Produto" : "Novo Produto"}</h2>
              <form
                onSubmit={e => {
                  e.preventDefault()
                  saveProduct()
                }}
              >
                <input
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Nome"
                  value={form.name}
                  onChange={e => setForm({ ...form, name: e.target.value })}
                  required
                />
                <input
                  type="number"
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Preço"
                  value={form.price}
                  onChange={e => setForm({ ...form, price: Number(e.target.value) })}
                  min={0}
                  step={0.01}
                  required
                />
                <input
                  type="number"
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Estoque"
                  value={form.stock}
                  onChange={e => setForm({ ...form, stock: Number(e.target.value) })}
                  min={0}
                  required
                />
                <textarea
                  className="border w-full p-2 mb-4 rounded"
                  placeholder="Descrição"
                  value={form.description}
                  onChange={e => setForm({ ...form, description: e.target.value })}
                />
                <div className="flex justify-end gap-2">
                  <button
                    type="button"
                    onClick={() => setShowModal(false)}
                    className="px-4 py-2 rounded border"
                  >
                    Cancelar
                  </button>
                  <button
                    type="submit"
                    className="px-4 py-2 rounded bg-blue-600 text-white hover:bg-blue-700"
                  >
                    Salvar
                  </button>
                </div>
              </form>
            </div>
          </div>
        )}
      </div>
    </AdminLayout>
  )
}
import type { NextApiRequest, NextApiResponse } from "next"

let products = [
  {
    id: "1",
    name: "Produto Exemplo",
    price: 100,
    stock: 50,
    description: "Descrição do produto"
  }
]

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method === "GET") {
    res.status(200).json(products)
  } else if (req.method === "POST") {
    const { name, price, stock, description } = req.body
    const newProduct = { id: String(Date.now()), name, price, stock, description }
    products.push(newProduct)
    res.status(201).json(newProduct)
  } else if (req.method === "PUT") {
    const { id, name, price, stock, description } = req.body
    products = products.map(product =>
      product.id === id ? { id, name, price, stock, description } : product
    )
    res.status(200).json({ message: "Produto atualizado" })
  } else if (req.method === "DELETE") {
    const { id } = req.query
    products = products.filter(product => product.id !== id)
    res.status(204).end()
  } else {
    res.status(405).end()
  }
import { useState } from "react"
import useSWR from "swr"
import axios from "axios"
import AdminLayout from "@/components/admin/AdminLayout"
import { useRoleGuard } from "@/hooks/useRoleGuard"

interface Campaign {
  id: string
  name: string
  budget: number
  startDate: string
  endDate: string
  status: string
}

export default function AdminCampaigns() {
  useRoleGuard(["admin", "editor"])

  const fetcher = (url: string) => axios.get(url).then(res => res.data)
  const { data: campaigns, mutate } = useSWR<Campaign[]>("/api/campaigns", fetcher)

  const [editingCampaign, setEditingCampaign] = useState<Campaign | null>(null)
  const [showModal, setShowModal] = useState(false)
  const [form, setForm] = useState({
    name: "",
    budget: 0,
    startDate: "",
    endDate: "",
    status: "Ativa"
  })

  function openModal(campaign?: Campaign) {
    if (campaign) {
      setForm(campaign)
      setEditingCampaign(campaign)
    } else {
      setForm({ name: "", budget: 0, startDate: "", endDate: "", status: "Ativa" })
      setEditingCampaign(null)
    }
    setShowModal(true)
  }

  async function saveCampaign() {
    if (editingCampaign) {
      await axios.put("/api/campaigns", { id: editingCampaign.id, ...form })
    } else {
      await axios.post("/api/campaigns", form)
    }
    mutate()
    setShowModal(false)
  }

  async function deleteCampaign(id: string) {
    if (confirm("Deseja realmente excluir esta campanha?")) {
      await axios.delete("/api/campaigns?id=" + id)
      mutate()
    }
  }

  return (
    <AdminLayout>
      <div>
        <button
          onClick={() => openModal()}
          className="mb-4 bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
        >
          Nova Campanha
        </button>

        <table className="w-full border-collapse border border-gray-300 text-sm">
          <thead>
            <tr>
              <th className="border border-gray-300 p-2">Nome</th>
              <th className="border border-gray-300 p-2">Orçamento</th>
              <th className="border border-gray-300 p-2">Início</th>
              <th className="border border-gray-300 p-2">Fim</th>
              <th className="border border-gray-300 p-2">Status</th>
              <th className="border border-gray-300 p-2">Ações</th>
            </tr>
          </thead>
          <tbody>
            {campaigns?.map(campaign => (
              <tr key={campaign.id}>
                <td className="border border-gray-300 p-2">{campaign.name}</td>
                <td className="border border-gray-300 p-2">R$ {campaign.budget.toFixed(2)}</td>
                <td className="border border-gray-300 p-2">{campaign.startDate}</td>
                <td className="border border-gray-300 p-2">{campaign.endDate}</td>
                <td className="border border-gray-300 p-2">{campaign.status}</td>
                <td className="border border-gray-300 p-2 space-x-2">
                  <button
                    onClick={() => openModal(campaign)}
                    className="text-blue-600 hover:underline"
                  >
                    Editar
                  </button>
                  <button
                    onClick={() => deleteCampaign(campaign.id)}
                    className="text-red-600 hover:underline"
                  >
                    Excluir
                  </button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>

        {showModal && (
          <div className="fixed inset-0 bg-black bg-opacity-30 flex items-center justify-center">
            <div className="bg-white p-6 rounded shadow w-96">
              <h2 className="text-xl mb-4">{editingCampaign ? "Editar Campanha" : "Nova Campanha"}</h2>
              <form
                onSubmit={e => {
                  e.preventDefault()
                  saveCampaign()
                }}
              >
                <input
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Nome"
                  value={form.name}
                  onChange={e => setForm({ ...form, name: e.target.value })}
                  required
                />
                <input
                  type="number"
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Orçamento"
                  value={form.budget}
                  onChange={e => setForm({ ...form, budget: Number(e.target.value) })}
                  min={0}
                  step={0.01}
                  required
                />
                <label className="block mb-1 font-semibold">Data de Início</label>
                <input
                  type="date"
                  className="border w-full p-2 mb-3 rounded"
                  value={form.startDate}
                  onChange={e => setForm({ ...form, startDate: e.target.value })}
                  required
                />
                <label className="block mb-1 font-semibold">Data de Fim</label>
                <input
                  type="date"
                  className="border w-full p-2 mb-3 rounded"
                  value={form.endDate}
                  onChange={e => setForm({ ...form, endDate: e.target.value })}
                  required
                />
                <label className="block mb-1 font-semibold">Status</label>
                <select
                  className="border w-full p-2 mb-4 rounded"
                  value={form.status}
                  onChange={e => setForm({ ...form, status: e.target.value })}
                >
                  <option value="Ativa">Ativa</option>
                  <option value="Pausada">Pausada</option>
                  <option value="Finalizada">Finalizada</option>
                </select>

                <div className="flex justify-end gap-2">
                  <button
                    type="button"
                    onClick={() => setShowModal(false)}
                    className="px-4 py-2 rounded border"
                  >
                    Cancelar
                  </button>
                  <button
                    type="submit"
                    className="px-4 py-2 rounded bg-blue-600 text-white hover:bg-blue-700"
                  >
                    Salvar
                  </button>
                </div>
              </form>
            </div>
          </div>
        )}
      </div>
    </AdminLayout>
  )
}
import type { NextApiRequest, NextApiResponse } from "next"

let campaigns = [
  {
    id: "1",
    name: "Campanha Exemplo",
    budget: 1500,
    startDate: "2025-08-01",
    endDate: "2025-09-01",
    status: "Ativa"
  }
]

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method === "GET") {
    res.status(200).json(campaigns)
  } else if (req.method === "POST") {
    const { name, budget, startDate, endDate, status } = req.body
    const newCampaign = { id: String(Date.now()), name, budget, startDate, endDate, status }
    campaigns.push(newCampaign)
    res.status(201).json(newCampaign)
  } else if (req.method === "PUT") {
    const { id, name, budget, startDate, endDate, status } = req.body
    campaigns = campaigns.map(c =>
      c.id === id ? { id, name, budget, startDate, endDate, status } : c
    )
    res.status(200).json({ message: "Campanha atualizada" })
  } else if (req.method === "DELETE") {
    const { id } = req.query
    campaigns = campaigns.filter(c => c.id !== id)
    res.status(204).end()
  } else {
    res.status(405).end()
  }
}
import { useState } from "react"
import useSWR from "swr"
import axios from "axios"
import AdminLayout from "@/components/admin/AdminLayout"
import { useRoleGuard } from "@/hooks/useRoleGuard"

interface Transaction {
  id: string
  description: string
  amount: number
  date: string
  type: "Receita" | "Despesa"
}

export default function AdminFinancials() {
  useRoleGuard(["admin", "financeiro"])

  const fetcher = (url: string) => axios.get(url).then(res => res.data)
  const { data: transactions, mutate } = useSWR<Transaction[]>("/api/financials", fetcher)

  const [editingTransaction, setEditingTransaction] = useState<Transaction | null>(null)
  const [showModal, setShowModal] = useState(false)
  const [form, setForm] = useState({
    description: "",
    amount: 0,
    date: "",
    type: "Receita" as "Receita" | "Despesa"
  })

  function openModal(transaction?: Transaction) {
    if (transaction) {
      setForm(transaction)
      setEditingTransaction(transaction)
    } else {
      setForm({ description: "", amount: 0, date: "", type: "Receita" })
      setEditingTransaction(null)
    }
    setShowModal(true)
  }

  async function saveTransaction() {
    if (editingTransaction) {
      await axios.put("/api/financials", { id: editingTransaction.id, ...form })
    } else {
      await axios.post("/api/financials", form)
    }
    mutate()
    setShowModal(false)
  }

  async function deleteTransaction(id: string) {
    if (confirm("Deseja realmente excluir esta transação?")) {
      await axios.delete("/api/financials?id=" + id)
      mutate()
    }
  }

  return (
    <AdminLayout>
      <div>
        <button
          onClick={() => openModal()}
          className="mb-4 bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
        >
          Nova Transação
        </button>

        <table className="w-full border-collapse border border-gray-300 text-sm">
          <thead>
            <tr>
              <th className="border border-gray-300 p-2">Descrição</th>
              <th className="border border-gray-300 p-2">Valor</th>
              <th className="border border-gray-300 p-2">Data</th>
              <th className="border border-gray-300 p-2">Tipo</th>
              <th className="border border-gray-300 p-2">Ações</th>
            </tr>
          </thead>
          <tbody>
            {transactions?.map(tx => (
              <tr key={tx.id}>
                <td className="border border-gray-300 p-2">{tx.description}</td>
                <td className={`border border-gray-300 p-2 ${tx.type === "Receita" ? "text-green-600" : "text-red-600"}`}>
                  R$ {tx.amount.toFixed(2)}
                </td>
                <td className="border border-gray-300 p-2">{tx.date}</td>
                <td className="border border-gray-300 p-2">{tx.type}</td>
                <td className="border border-gray-300 p-2 space-x-2">
                  <button
                    onClick={() => openModal(tx)}
                    className="text-blue-600 hover:underline"
                  >
                    Editar
                  </button>
                  <button
                    onClick={() => deleteTransaction(tx.id)}
                    className="text-red-600 hover:underline"
                  >
                    Excluir
                  </button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>

        {showModal && (
          <div className="fixed inset-0 bg-black bg-opacity-30 flex items-center justify-center">
            <div className="bg-white p-6 rounded shadow w-96">
              <h2 className="text-xl mb-4">{editingTransaction ? "Editar Transação" : "Nova Transação"}</h2>
              <form
                onSubmit={e => {
                  e.preventDefault()
                  saveTransaction()
                }}
              >
                <input
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Descrição"
                  value={form.description}
                  onChange={e => setForm({ ...form, description: e.target.value })}
                  required
                />
                <input
                  type="number"
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Valor"
                  value={form.amount}
                  onChange={e => setForm({ ...form, amount: Number(e.target.value) })}
                  min={0}
                  step={0.01}
                  required
                />
                <input
                  type="date"
                  className="border w-full p-2 mb-3 rounded"
                  value={form.date}
                  onChange={e => setForm({ ...form, date: e.target.value })}
                  required
                />
                <select
                  className="border w-full p-2 mb-4 rounded"
                  value={form.type}
                  onChange={e => setForm({ ...form, type: e.target.value as "Receita" | "Despesa" })}
                >
                  <option value="Receita">Receita</option>
                  <option value="Despesa">Despesa</option>
                </select>

                <div className="flex justify-end gap-2">
                  <button
                    type="button"
                    onClick={() => setShowModal(false)}
                    className="px-4 py-2 rounded border"
                  >
                    Cancelar
                  </button>
                  <button
                    type="submit"
                    className="px-4 py-2 rounded bg-blue-600 text-white hover:bg-blue-700"
                  >
                    Salvar
                  </button>
                </div>
              </form>
            </div>
          </div>
        )}
      </div>
    </AdminLayout>
  )
}
import type { NextApiRequest, NextApiResponse } from "next"

let transactions = [
  {
    id: "1",
    description: "Venda Produto X",
    amount: 500,
    date: "2025-08-05",
    type: "Receita"
  }
]

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method === "GET") {
    res.status(200).json(transactions)
  } else if (req.method === "POST") {
    const { description, amount, date, type } = req.body
    const newTx = { id: String(Date.now()), description, amount, date, type }
    transactions.push(newTx)
    res.status(201).json(newTx)
  } else if (req.method === "PUT") {
    const { id, description, amount, date, type } = req.body
    transactions = transactions.map(tx =>
      tx.id === id ? { id, description, amount, date, type } : tx
    )
    res.status(200).json({ message: "Transação atualizada" })
  } else if (req.method === "DELETE") {
    const { id } = req.query
    transactions = transactions.filter(tx => tx.id !== id)
    res.status(204).end()
  } else {
    res.status(405).end()
  }
              <th className="border border-gray-300 p-2">Data Entrega</th>
              <th className="border border-gray-300 p-2">Código Rastreamento</th>
              <th className="border border-gray-300 p-2">Ações</th>
            </tr>
          </thead>
          <tbody>
            {logistics?.map(logistic => (
              <tr key={logistic.id}>
                <td className="border border-gray-300 p-2">{logistic.orderNumber}</td>
                <td className="border border-gray-300 p-2">{logistic.status}</td>
                <td className="border border-gray-300 p-2">{logistic.deliveryDate}</td>
                <td className="border border-gray-300 p-2">{logistic.trackingCode}</td>
                <td className="border border-gray-300 p-2 space-x-2">
                  <button
                    onClick={() => openModal(logistic)}
                    className="text-blue-600 hover:underline"
                  >
                    Editar
                  </button>
                  <button
                    onClick={() => deleteLogistic(logistic.id)}
                    className="text-red-600 hover:underline"
                  >
                    Excluir
                  </button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>

        {showModal && (
          <div className="fixed inset-0 bg-black bg-opacity-30 flex items-center justify-center">
            <div className="bg-white p-6 rounded shadow w-96">
              <h2 className="text-xl mb-4">{editingLogistic ? "Editar Registro" : "Novo Registro"}</h2>
              <form
                onSubmit={e => {
                  e.preventDefault()
                  saveLogistic()
                }}
              >
                <input
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Número do Pedido"
                  value={form.orderNumber}
                  onChange={e => setForm({ ...form, orderNumber: e.target.value })}
                  required
                />
                <select
                  className="border w-full p-2 mb-3 rounded"
                  value={form.status}
                  onChange={e => setForm({ ...form, status: e.target.value })}
                  required
                >
                  <option value="Em transporte">Em transporte</option>
                  <option value="Entregue">Entregue</option>
                  <option value="Aguardando coleta">Aguardando coleta</option>
                  <option value="Cancelado">Cancelado</option>
                </select>
                <label className="block mb-1 font-semibold">Data de Entrega</label>
                <input
                  type="date"
                  className="border w-full p-2 mb-3 rounded"
                  value={form.deliveryDate}
                  onChange={e => setForm({ ...form, deliveryDate: e.target.value })}
                  required
                />
                <input
                  className="border w-full p-2 mb-4 rounded"
                  placeholder="Código de Rastreamento"
                  value={form.trackingCode}
                  onChange={e => setForm({ ...form, trackingCode: e.target.value })}
                />
                <div className="flex justify-end gap-2">
                  <button
                    type="button"
                    onClick={() => setShowModal(false)}
                    className="px-4 py-2 rounded border"
                  >
                    Cancelar
                  </button>
                  <button
                    type="submit"
                    className="px-4 py-2 rounded bg-blue-600 text-white hover:bg-blue-700"
                  >
                    Salvar
                  </button>
                </div>
              </form>
            </div>
          </div>
        )}
      </div>
    </AdminLayout>
  )
}
import type { NextApiRequest, NextApiResponse } from "next"

let logistics = [
  {
    id: "1",
    orderNumber: "123456",
    status: "Em transporte",
    deliveryDate: "2025-08-15",
    trackingCode: "TRACK123456"
  }
]

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method === "GET") {
    res.status(200).json(logistics)
  } else if (req.method === "POST") {
    const { orderNumber, status, deliveryDate, trackingCode } = req.body
    const newLogistic = { id: String(Date.now()), orderNumber, status, deliveryDate, trackingCode }
    logistics.push(newLogistic)
    res.status(201).json(newLogistic)
  } else if (req.method === "PUT") {
    const { id, orderNumber, status, deliveryDate, trackingCode } = req.body
    logistics = logistics.map(l =>
      l.id === id ? { id, orderNumber, status, deliveryDate, trackingCode } : l
    )
    res.status(200).json({ message: "Registro atualizado" })
  } else if (req.method === "DELETE") {
    const { id } = req.query
    logistics = logistics.filter(l => l.id !== id)
    res.status(204).end()
  } else {
    res.status(405).end()
  }
}
import { useState } from "react"
import useSWR from "swr"
import axios from "axios"
import AdminLayout from "@/components/admin/AdminLayout"
import { useRoleGuard } from "@/hooks/useRoleGuard"

interface ProductionOrder {
  id: string
  product: string
  quantity: number
  status: string
  deadline: string
}

export default function AdminProduction() {
  useRoleGuard(["admin", "produção"])

  const fetcher = (url: string) => axios.get(url).then(res => res.data)
  const { data: orders, mutate } = useSWR<ProductionOrder[]>("/api/production", fetcher)

  const [editingOrder, setEditingOrder] = useState<ProductionOrder | null>(null)
  const [showModal, setShowModal] = useState(false)
  const [form, setForm] = useState({
    product: "",
    quantity: 1,
    status: "Pendente",
    deadline: ""
  })

  function openModal(order?: ProductionOrder) {
    if (order) {
      setForm(order)
      setEditingOrder(order)
    } else {
      setForm({ product: "", quantity: 1, status: "Pendente", deadline: "" })
      setEditingOrder(null)
    }
    setShowModal(true)
  }

  async function saveOrder() {
    if (editingOrder) {
      await axios.put("/api/production", { id: editingOrder.id, ...form })
    } else {
      await axios.post("/api/production", form)
    }
    mutate()
    setShowModal(false)
  }

  async function deleteOrder(id: string) {
    if (confirm("Deseja realmente excluir esta ordem de produção?")) {
      await axios.delete("/api/production?id=" + id)
      mutate()
    }
  }

  return (
    <AdminLayout>
      <div>
        <button
          onClick={() => openModal()}
          className="mb-4 bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
        >
          Nova Ordem de Produção
        </button>

        <table className="w-full border-collapse border border-gray-300 text-sm">
          <thead>
            <tr>
              <th className="border border-gray-300 p-2">Produto</th>
              <th className="border border-gray-300 p-2">Quantidade</th>
              <th className="border border-gray-300 p-2">Status</th>
              <th className="border border-gray-300 p-2">Prazo</th>
              <th className="border border-gray-300 p-2">Ações</th>
            </tr>
          </thead>
          <tbody>
            {orders?.map(order => (
              <tr key={order.id}>
                <td className="border border-gray-300 p-2">{order.product}</td>
                <td className="border border-gray-300 p-2">{order.quantity}</td>
                <td className="border border-gray-300 p-2">{order.status}</td>
                <td className="border border-gray-300 p-2">{order.deadline}</td>
                <td className="border border-gray-300 p-2 space-x-2">
                  <button
                    onClick={() => openModal(order)}
                    className="text-blue-600 hover:underline"
                  >
                    Editar
                  </button>
                  <button
                    onClick={() => deleteOrder(order.id)}
                    className="text-red-600 hover:underline"
                  >
                    Excluir
                  </button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>

        {showModal && (
          <div className="fixed inset-0 bg-black bg-opacity-30 flex items-center justify-center">
            <div className="bg-white p-6 rounded shadow w-96">
              <h2 className="text-xl mb-4">{editingOrder ? "Editar Ordem" : "Nova Ordem"}</h2>
              <form
                onSubmit={e => {
                  e.preventDefault()
                  saveOrder()
                }}
              >
                <input
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Produto"
                  value={form.product}
                  onChange={e => setForm({ ...form, product: e.target.value })}
                  required
                />
                <input
                  type="number"
                  className="border w-full p-2 mb-3 rounded"
                  placeholder="Quantidade"
                  value={form.quantity}
                  min={1}
                  onChange={e => setForm({ ...form, quantity: Number(e.target.value) })}
                  required
                />
                <select
                  className="border w-full p-2 mb-3 rounded"
                  value={form.status}
                  onChange={e => setForm({ ...form, status: e.target.value })}
                  required
                >
                  <option value="Pendente">Pendente</option>
                  <option value="Em produção">Em produção</option>
                  <option value="Finalizado">Finalizado</option>
                  <option value="Cancelado">Cancelado</option>
                </select>
                <label className="block mb-1 font-semibold">Prazo</label>
                <input
                  type="date"
                  className="border w-full p-2 mb-4 rounded"
                  value={form.deadline}
                  onChange={e => setForm({ ...form, deadline: e.target.value })}
                  required
                />
                <div className="flex justify-end gap-2">
                  <button
                    type="button"
                    onClick={() => setShowModal(false)}
                    className="px-4 py-2 rounded border"
                  >
                    Cancelar
                  </button>
                  <button
                    type="submit"
                    className="px-4 py-2 rounded bg-blue-600 text-white hover:bg-blue-700"
                  >
                    Salvar
                  </button>
                </div>
              </form>
            </div>
          </div>
        )}
      </div>
    </AdminLayout>
  )
}
import type { NextApiRequest, NextApiResponse } from "next"

let productionOrders = [
  {
    id: "1",
    product: "Produto X",
    quantity: 100,
    status: "Pendente",
    deadline: "2025-08-20"
  }
]

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method === "GET") {
    res.status(200).json(productionOrders)
  } else if (req.method === "POST") {
    const { product, quantity, status, deadline } = req.body
    const newOrder = { id: String(Date.now()), product, quantity, status, deadline }
    productionOrders.push(newOrder)
    res.status(201).json(newOrder)
  } else if (req.method === "PUT") {
    const { id, product, quantity, status, deadline } = req.body
    productionOrders = productionOrders.map(o =>
      o.id === id ? { id, product, quantity, status, deadline } : o
    )
    res.status(200).json({ message: "Ordem atualizada" })
  } else if (req.method === "DELETE") {
    const { id } = req.query
    productionOrders = productionOrders.filter(o => o.id !== id)
    res.status(204).end()
  } else {
    res.status(405).end()
  }
}
import AdminLayout from "@/components/admin/AdminLayout"

export default function LandingView() {
  return (
    <AdminLayout>
      <div className="max-w-4xl mx-auto p-6 bg-white rounded shadow">
        <h1 className="text-3xl font-bold mb-4">Landing Page Preview</h1>
        <p>Aqui você pode visualizar a landing page montada com os dados atuais.</p>
        {/* Você pode integrar um iframe ou componente para mostrar o preview da landing page dinâmica */}
      </div>
    </AdminLayout>
  )
}
import { useState } from "react"
import AdminLayout from "@/components/admin/AdminLayout"

export default function LandingEditor() {
  const [headline, setHeadline] = useState("Bem-vindo ao Bruooker")
  const [subHeadline, setSubHeadline] = useState("Sua solução completa para acelerar negócios")
  const [ctaText, setCtaText] = useState("Quero saber mais")

  // Pode adicionar mais campos para editar texto, imagens, cores etc.

  return (
    <AdminLayout>
      <div className="max-w-4xl mx-auto p-6 bg-white rounded shadow space-y-6">
        <h1 className="text-3xl font-bold mb-4">Editor da Landing Page</h1>

        <div>
          <label className="block font-semibold mb-1">Headline</label>
          <input
            className="border w-full p-2 rounded"
            value={headline}
            onChange={e => setHeadline(e.target.value)}
          />
        </div>

        <div>
          <label className="block font-semibold mb-1">Subheadline</label>
          <input
            className="border w-full p-2 rounded"
            value={subHeadline}
            onChange={e => setSubHeadline(e.target.value)}
